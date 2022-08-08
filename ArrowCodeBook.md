# 《Apache Arrow C++ Codebook》

本编文档收集了展示了一些使用者可能在使用Arrow开发时面临的通用场景。文档中的示例为如何解决此类事物提供了强力且有效的解决方案。

## 使用C++接口

本章会介绍一些只要你要用C++接口就必须要清楚的概念。

### 使用Status和Result

C++库一般不得不选择使用抛出异常或者返回错误码来提示错误。Arrow选择返回Status和Result，这就比使用整数作返回值更容易清楚失败的原因和时机。

每次检查操作的Status是否成功是十分重要的，不过这个就显得比较乏味了：

```c++
std::function<arrow::Status()> test_fn = [] {
  arrow::NullBuilder builder;
  arrow::Status st = builder.Reserve(2);
  // Tedious return value check
  if (!st.ok()) {
    return st;
  }
  st = builder.AppendNulls(-1);
  // Tedious return value check
  if (!st.ok()) {
    return st;
  }
  rout << "Appended -1 null values?" << std::endl;
  return arrow::Status::OK();
};
arrow::Status st = test_fn();
rout << st << std::endl;
```

output:

```
Invalid: length must be positive
```

于是，`ARROW_RETURN_NOT_OK`宏可以帮你解决部分无聊的工作。他会在`Status`或`Result`为失败的时候直接返回。

```c++
std::function<arrow::Status()> test_fn = [] {
  arrow::NullBuilder builder;
  ARROW_RETURN_NOT_OK(builder.Reserve(2));
  ARROW_RETURN_NOT_OK(builder.AppendNulls(-1));
  rout << "Appended -1 null values?" << std::endl;
  return arrow::Status::OK();
};
arrow::Status st = test_fn();
rout << st << std::endl;
```

output:

```
Invalid: length must be positive
```

### 使用Visitor模式

Arrow中的`arrow::DataType`,`arrow::Scalar`和`arrow::Array`对每种Arrow支持的类型都有一些特殊子类。为了将各个子类的逻辑抽象出来，你可以使用visitor模式。Arrow提供的内联模板函数可以帮你有效地使用visitor。

> 我觉得其本质类似于对各种类型进行不同的处理方式？

官方提供了：

- [arrow::VisitTypeInline()](https://arrow.apache.org/docs/cpp/api/utilities.html#_CPPv4I0EN5arrow15VisitTypeInlineE6StatusRK8DataTypeP7VISITOR)
- [arrow::VisitScalarInline()](https://arrow.apache.org/docs/cpp/api/utilities.html#_CPPv4I0EN5arrow17VisitScalarInlineE6StatusRK6ScalarP7VISITOR)
- [arrow::VisitArrayInline()](https://arrow.apache.org/docs/cpp/api/utilities.html#_CPPv4I0EN5arrow16VisitArrayInlineE6StatusRK5ArrayP7VISITOR)

#### 生成随机数据

> 可见[Generate Random Data for a Given Schema](https://arrow.apache.org/cookbook/cpp/create.html#generate-random-data-example)。

本文见[对已知表结构生成随机数据](#对已知表结构生成随机数据)

#### 生成跨Arrow类型的计算

> 代码在 [此处跳转](https://github.com/ZhengqiaoWang/ArrowDocsZhCN/tree/master/cpp/code_book/demo_sum)

Array visitors在写处理多种array类型的函数时很有效。但是，为每个类型实现visitor是冗余的。好消息是，Arrow提供类型traits，这允许你使用模板函数来处理不同类型的子集。下面的这个例子将会利用`arrow::enable_if_number`来证明在一个表中使用一个能对`int`和`float`类型数组的visitor即可实现求和。

```c++
class TableSummation
{
    double partial = 0.0;

public:
    arrow::Result<double> Compute(std::shared_ptr<arrow::RecordBatch> batch)
    {
        for (std::shared_ptr<arrow::Array> array : batch->columns())
        {

            ARROW_RETURN_NOT_OK(arrow::VisitArrayInline(*array, this));
        }
        return partial;
    }

    // Default implementation

    arrow::Status Visit(const arrow::Array &array)
    {
        return arrow::Status::NotImplemented("Can not compute sum for array of type ", array.type()->ToString());
    }

    template <typename ArrayType, typename T = typename ArrayType::TypeClass>

    arrow::enable_if_number<T, arrow::Status> Visit(const ArrayType &array)
    {
        for (arrow::util::optional<typename T::c_type> value : array)
        {
            if (value.has_value())
            {
                partial += static_cast<double>(value.value());
            }
        }
        return arrow::Status::OK();
    }

}; // TableSummation
```

```c++
std::shared_ptr<arrow::Schema> schema = arrow::schema({
    arrow::field("a", arrow::int32()),
    arrow::field("b", arrow::float64()),
});
int32_t num_rows = 3;
std::vector<std::shared_ptr<arrow::Array>> columns;

arrow::Int32Builder a_builder = arrow::Int32Builder();
std::vector<int32_t> a_vals = {1, 2, 3};
ARROW_RETURN_NOT_OK(a_builder.AppendValues(a_vals));
ARROW_ASSIGN_OR_RAISE(auto a_arr, a_builder.Finish());
columns.push_back(a_arr);

arrow::DoubleBuilder b_builder = arrow::DoubleBuilder();
std::vector<double> b_vals = {4.0, 5.0, 6.0};
ARROW_RETURN_NOT_OK(b_builder.AppendValues(b_vals));
ARROW_ASSIGN_OR_RAISE(auto b_arr, b_builder.Finish());
columns.push_back(b_arr);

auto batch = arrow::RecordBatch::Make(schema, num_rows, columns);

// Call
TableSummation summation;
ARROW_ASSIGN_OR_RAISE(auto total, summation.Compute(batch));

rout << "Total is " << total;
```

output:

```text
Total is 21
```

## 创建Arrow对象

本节介绍了Arrow的Arrays、Tables、Tensors和其他Arrow实体类。

### 从STL创建Arrays

> 代码在 [此处跳转](https://github.com/ZhengqiaoWang/ArrowDocsZhCN/tree/master/cpp/code_book/arrays)

`arrow::ArrayBuilder`可以方便地使用已有的C++数据构建Arrow arrays对象：

```c++
arrow::Int32Builder builder;
ARROW_RETURN_NOT_OK(builder.Append(1));
ARROW_RETURN_NOT_OK(builder.Append(2));
ARROW_RETURN_NOT_OK(builder.Append(3));
ARROW_ASSIGN_OR_RAISE(std::shared_ptr<arrow::Array> arr, builder.Finish())
cout << arr->ToString() << std::endl;
```

> Builders会拷贝内存然后插入数据，并花费一定的时间。

Builders也可以使用STL容器：

```c++
// Raw pointers
arrow::Int64Builder long_builder = arrow::Int64Builder();
std::array<int64_t, 4> values = {1, 2, 3, 4};
ARROW_RETURN_NOT_OK(long_builder.AppendValues(values.data(), values.size()));
ARROW_ASSIGN_OR_RAISE(std::shared_ptr<arrow::Array> arr, long_builder.Finish());
cout << arr->ToString() << std::endl;

// Vectors
arrow::StringBuilder str_builder = arrow::StringBuilder();
std::vector<std::string> strvals = {"x", "y", "z"};
ARROW_RETURN_NOT_OK(str_builder.AppendValues(strvals));
ARROW_ASSIGN_OR_RAISE(arr, str_builder.Finish());
cout << arr->ToString() << std::endl;

// Iterators
arrow::DoubleBuilder dbl_builder = arrow::DoubleBuilder();
std::set<double> dblvals = {1.1, 1.1, 2.3};
ARROW_RETURN_NOT_OK(dbl_builder.AppendValues(dblvals.begin(), dblvals.end()));
ARROW_ASSIGN_OR_RAISE(arr, dbl_builder.Finish());
cout << arr->ToString() << std::endl;
```

> `ARROW_ASSIGN_OR_RAISE`具有一定的局限性，比如操作非原子性等，可见其注释。其原理是使用std::move过去，所以注意原来的容器会失效。

### 对已知表结构生成随机数据

> 代码在 [此处跳转](https://github.com/ZhengqiaoWang/ArrowDocsZhCN/tree/master/cpp/code_book/random_data_schema)

使用`type visitor`为已知表结构生成随即数据是一种很不错的办法。下面的示例只实现了`double arrays`和`list arrays`的接口，可以拓展成其他各类接口。

```c++
class RandomBatchGenerator
{

public:
    std::shared_ptr<arrow::Schema> schema;
    RandomBatchGenerator(std::shared_ptr<arrow::Schema> schema) : schema(schema){};
    arrow::Result<std::shared_ptr<arrow::RecordBatch>> Generate(int32_t num_rows)
    {
        num_rows_ = num_rows;
        for (std::shared_ptr<arrow::Field> field : schema->fields())
        {
            ARROW_RETURN_NOT_OK(arrow::VisitTypeInline(*field->type(), this));
        }
        return arrow::RecordBatch::Make(schema, num_rows, arrays_);
    }

    // Default implementation
    arrow::Status Visit(const arrow::DataType &type)
    {
        cout << "visit invalid type:" << type.ToString() << endl;
        return arrow::Status::NotImplemented("Generating data for", type.ToString());
    }

    arrow::Status Visit(const arrow::DoubleType &)
    {
        auto builder = arrow::DoubleBuilder();
        std::normal_distribution<> d{/*mean=*/5.0, /*stddev=*/2.0}; // 正态分布
        for (int32_t i = 0; i < num_rows_; ++i)
        {
            builder.Append(d(gen_));
        }

        ARROW_ASSIGN_OR_RAISE(auto array, builder.Finish());
        arrays_.push_back(array);
        return arrow::Status::OK();
    }

    arrow::Status Visit(const arrow::ListType &type)
    {
        // Generate offsets first, which determines number of values in sub-array
        std::poisson_distribution<> d{/*mean=*/4}; // 产生随机非负整数值i，按离散概率函数分布
        auto builder = arrow::Int32Builder();
        builder.Append(0); // 因为ARROW_ASSIGN_OR_RAISE要求必须至少有一个元素，否则会core dump

        int32_t last_val = 0;
        for (int32_t i = 0; i < num_rows_; ++i)
        {
            last_val += d(gen_);
            builder.Append(last_val);
        }
        ARROW_ASSIGN_OR_RAISE(auto offsets, builder.Finish());
        cout << "!!" << offsets->ToString() << endl;
        // 子列表长度自定，所以需要一个新的生成器。类型设定为List中的元素类型
        RandomBatchGenerator value_gen(arrow::schema({arrow::field("x", type.value_type())}));
        // 设置offsets列表的所有元素的值之和为子列表的长度
        ARROW_ASSIGN_OR_RAISE(auto inner_batch, value_gen.Generate(last_val));

        // offsets保存0-随机数，则在array中添加(随机数+1)个数量的值，FromArrays用法见testFromArrays
        std::shared_ptr<arrow::Array> values = inner_batch->column(0);
        ARROW_ASSIGN_OR_RAISE(auto array, arrow::ListArray::FromArrays(*offsets.get(), *values.get()));
        arrays_.push_back(array);
        return arrow::Status::OK();
    }

protected:
    std::random_device rd_{};
    std::mt19937 gen_{rd_()}; // 随机种子
    std::vector<std::shared_ptr<arrow::Array>> arrays_;
    int32_t num_rows_;

}; // RandomBatchGenerator
```

然后你可以使用上述的随机数生成器来生成任意支持的表了：

```c++
arrow::Status func()
{
    std::shared_ptr<arrow::Schema> schema =
        arrow::schema({arrow::field("x", arrow::float64()),
                       arrow::field("y", arrow::list(arrow::float64()))});

    RandomBatchGenerator generator(schema);
    ARROW_ASSIGN_OR_RAISE(std::shared_ptr<arrow::RecordBatch> batch, generator.Generate(2));

    cout << "Created batch: " << endl
         << batch->ToString();

    // Consider using ValidateFull to check correctness
    ARROW_RETURN_NOT_OK(batch->ValidateFull());

    return arrow::Status::OK();
}
```

> 以下内容是在理解上述代码时产生的笔记：
>
> `arrow::ListArray::FromArrays(offsets, values)`的作用：将values中的值，根据offsets进行拆分，形成多个列表，上述例子中，offsets只有2个值，分别为0和一个随机数，则输出了一个列表，包含了values中下标0-随机数的值。但如果与下面例子一样，设置offsets为0,2,5，则会输出两个列表，分别包含了values中下标0-1和2-4的数值。
>
> ```c++
> arrow::Status testFromArrays()
> {
>     arrow::Int32Builder int32_builder;
>     int32_builder.Append(0);
>     int32_builder.Append(2);
>     int32_builder.Append(5);
>     std::shared_ptr<arrow::Array> offsets;
> 
>     ARROW_ASSIGN_OR_RAISE(offsets, int32_builder.Finish());
> 
>     arrow::FloatBuilder float_builder;
>     float_builder.Append(8.0);
>     float_builder.Append(7.0);
>     float_builder.Append(6.0);
>     float_builder.Append(5.0);
>     float_builder.Append(4.0);
>     float_builder.Append(3.0);
>     
>     std::shared_ptr<arrow::Array> values;
>     ARROW_ASSIGN_OR_RAISE(values, float_builder.Finish());
> 
>     ARROW_ASSIGN_OR_RAISE(auto array, arrow::ListArray::FromArrays(*offsets.get(), *values.get()));
>     cout << array->ToString() << endl;
> 
>     return arrow::Status::OK();
> }
> ```
>
> 其结果为
>
> ```text
> [
>   [
>     8,
>     7
>   ],
>   [
>     6,
>     5,
>     4
>   ]
> ]
> ```
>
> 有意思的事情是，最后一个3没有被输出，所以说明是左闭右开的。

## 读写数据集

本节包含一些读写数据集的案例，这些数据集从一个或多个表数据中提取出。



### 读取分割后的数据集

> TODO: 本节因为对parquet不熟悉，故暂不做翻译和复现。

## Arrow Flight

Arrow Flight是一个针对tabular数据集优化的RPC库。

> [原文](https://arrow.apache.org/cookbook/cpp/flight.html)

TODO: 文中示例是使用parquet作展示，因为我并不需要使用parquet，或许可以使用CSV或者JSON还是二进制文件？不过因为我源码编译Arrow Flight失败，因此或许我只能通过包管理器的方式安装？

