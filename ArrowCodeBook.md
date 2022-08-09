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

```text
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

```text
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

### 构造数据集

`Parquet`是一个用于复杂数据的空间效率高的列式存储格式。Parquet C++的实现是Apache Arrow项目中的一部分，因此与Arrow结合紧密。

案例混合了`docs/cpp/parquet`和`cpp/examples/parquet/parquet_stream_api`，删除了我觉得可能干扰对代码理解中的部分，使得代码我认为可读性更高一些，更便于理解。

#### 使用流读写数据

> 源码参考`cpp/examples/parquet/parquet_stream_api/stream_reader_writer.cc`
>
> 代码在 [此处跳转](https://github.com/ZhengqiaoWang/ArrowDocsZhCN/blob/master/cpp/code_book/read_write_parquet/stream.cpp)

##### 写文件

首先我们需要先确定好输出的文件名以及相关的配置信息，并构建一个`schema`：

```c++
{
    std::shared_ptr<arrow::io::FileOutputStream> outfile;
    PARQUET_ASSIGN_OR_THROW(
        outfile,
        arrow::io::FileOutputStream::Open("test.parquet"));
    parquet::WriterProperties::Builder builder; // 这里使用了默认配置

    std::shared_ptr<parquet::schema::GroupNode> schema; // 注意此处是parquet的schema
}
```

设定`schema`结构

```c++
/**
 * @brief 构造Schema结构
 *
 * @param schema
 */
void setSchema(std::shared_ptr<parquet::schema::GroupNode> &schema)
{
    // 函数中各个类型符合以下转换关系
    // NodeVector
    // |-- Node
    // |-- Node
    // |-- ...
    // |-- Node
    //
    // GroupNode::Make(_,_,NodeVector) 即 将NodeVector转换为GroupNode
    parquet::schema::NodeVector fields;

    // Make函数(列名, 可选项, parquet存储的类型 ,使用时需转换成的类型, 存储参数)
    fields.push_back(parquet::schema::PrimitiveNode::Make(
        "string_field", parquet::Repetition::OPTIONAL, parquet::Type::BYTE_ARRAY,
        parquet::ConvertedType::UTF8));

    fields.push_back(parquet::schema::PrimitiveNode::Make(
        "char_field", parquet::Repetition::REQUIRED, parquet::Type::FIXED_LEN_BYTE_ARRAY,
        parquet::ConvertedType::NONE, 1));

    fields.push_back(parquet::schema::PrimitiveNode::Make(
        "char[4]_field", parquet::Repetition::REQUIRED, parquet::Type::FIXED_LEN_BYTE_ARRAY,
        parquet::ConvertedType::NONE, 4));

    fields.push_back(parquet::schema::PrimitiveNode::Make(
        "int8_field", parquet::Repetition::REQUIRED, parquet::Type::INT32,
        parquet::ConvertedType::INT_8));

    fields.push_back(parquet::schema::PrimitiveNode::Make(
        "uint16_field", parquet::Repetition::REQUIRED, parquet::Type::INT32,
        parquet::ConvertedType::UINT_16));

    fields.push_back(parquet::schema::PrimitiveNode::Make(
        "int32_field", parquet::Repetition::REQUIRED, parquet::Type::INT32,
        parquet::ConvertedType::INT_32));

    fields.push_back(parquet::schema::PrimitiveNode::Make(
        "uint64_field", parquet::Repetition::OPTIONAL, parquet::Type::INT64,
        parquet::ConvertedType::UINT_64)); // 内部以INT64存储，使用时按照UINT64使用

    fields.push_back(parquet::schema::PrimitiveNode::Make(
        "double_field", parquet::Repetition::REQUIRED, parquet::Type::DOUBLE,
        parquet::ConvertedType::NONE));

    // User defined timestamp type.
    fields.push_back(parquet::schema::PrimitiveNode::Make(
        "timestamp_field", parquet::Repetition::REQUIRED, parquet::Type::INT64,
        parquet::ConvertedType::TIMESTAMP_MICROS));

    fields.push_back(parquet::schema::PrimitiveNode::Make(
        "chrono_milliseconds_field", parquet::Repetition::REQUIRED, parquet::Type::INT64,
        parquet::ConvertedType::TIMESTAMP_MILLIS));

    schema = std::static_pointer_cast<parquet::schema::GroupNode>(parquet::schema::GroupNode::Make("schema", parquet::Repetition::REQUIRED, fields));
}
```

在该`schema`中，我们创建了若干列，每一列都规定了列名和格式规则。接下来我们通过流向文件中写数据：

```c++
    parquet::StreamWriter os{
        parquet::ParquetFileWriter::Open(outfile, schema, builder.build())};
    writeData(os);
```

```c++
void writeData(parquet::StreamWriter &os)
{
    char char4_array[] = "XYZ";
    int row_max = 10;
    for (int i = 0; i < row_max; ++i)
    {
        os << std::string("string_field:") + std::to_string('a' + i % 26);
        os << static_cast<char>('a' + i % 26);
        os << char4_array;
        os << static_cast<int8_t>(i % 256);
        os << static_cast<uint16_t>(10 * i);
        os << static_cast<int32_t>(-100 * i);
        os << static_cast<uint64_t>(100 * i);
        os << 1.1 * i;
        os << std::chrono::microseconds{(3 * i) * 1000000 + i}; // timestamp
        os << std::chrono::milliseconds{(3 * i) * 1000ull + i};
        os << parquet::EndRow;

        if (i == row_max / 2)
        {
            os << parquet::EndRowGroup;
        }
    }
    std::cout << "Parquet Stream Writing complete. rows: " << os.current_row() << std::endl;
}
```

于是我们就生成了一个文件`test.parquet`。

##### 读文件

读文件的操作和写一致，同样需要打开文件，定义读取数据类型，然后逐行读取：

```c++
    std::shared_ptr<arrow::io::ReadableFile> infile;

    PARQUET_ASSIGN_OR_THROW(infile, arrow::io::ReadableFile::Open("test.parquet"));
    parquet::StreamReader os{parquet::ParquetFileReader::Open(infile)};

    // 定义读取数据类型
    parquet::StreamReader::optional<std::string> opt_string; // 注意该选项可选
    char ch;
    char char_array[4];
    int8_t int8;
    uint16_t uint16;
    int32_t int32;
    parquet::StreamReader::optional<uint64_t> opt_uint64;
    double d;
    std::chrono::microseconds ts_user;
    std::chrono::milliseconds ts_ms;
```

读取数据：

```c++
    int i;
    for (i = 0; !os.eof(); ++i)
    {
        os >> opt_string;
        os >> ch;
        os >> char_array;
        os >> int8;
        os >> uint16;
        os >> int32;
        os >> opt_uint64;
        os >> d;
        os >> ts_user;
        os >> ts_ms;
        os >> parquet::EndRow;

        std::cout << *opt_string << " ";
        std::cout << ch << " ";
        std::cout << char_array << " ";
        std::cout << int8 << " ";
        std::cout << uint16 << " ";
        std::cout << int32 << " ";
        std::cout << *opt_uint64 << " ";
        std::cout << d << " ";
        std::cout << ts_user.count() << " ";
        std::cout << ts_ms.count() << " ";
        std::cout << std::endl;
    }

    std::cout << std::endl
              << "Total rows:" << i << std::endl;
```

得到输出结果:

```text
string_field:97 a XYZ  0 0 0 0 0 0 
string_field:98 b XYZ  10 -100 100 1.1 3000001 3001 
string_field:99 c XYZ  20 -200 200 2.2 6000002 6002 
string_field:100 d XYZ  30 -300 300 3.3 9000003 9003 
string_field:101 e XYZ  40 -400 400 4.4 12000004 12004 
string_field:102 f XYZ  50 -500 500 5.5 15000005 15005 
string_field:103 g XYZ  60 -600 600 6.6 18000006 18006 
string_field:104 h XYZ  70 -700 700 7.7 21000007 21007 
string_field:105 i XYZ 80 -800 800 8.8 24000008 24008 
string_field:106 j XYZ   90 -900 900 9.9 27000009 27009 
```

### 读写Arrow表数据

> 我觉得：上述的例子是我们很艰难地构建了`Schema`，并向里面流式按行插入数据。但实际上与Apache Arrow配合后，完全可以使用`arrow::Table`来代替`Schema`，二者理论上有相似的结构，且应该处于一个相同的抽象水平。
>
> 代码在 [此处跳转](https://github.com/ZhengqiaoWang/ArrowDocsZhCN/blob/master/cpp/code_book/read_write_parquet/arrow_table.cpp)

#### 写Table数据

在此，我们使用前面生成Table的办法，写一个Table声明和赋值函数：

```c++
std::shared_ptr<arrow::Table> generate_table()
{
    arrow::Int64Builder i64builder;
    for (int i = 1; i <= 5; ++i)
    {
        PARQUET_THROW_NOT_OK(i64builder.Append(i));
    }
    std::shared_ptr<arrow::Array> i64array;
    PARQUET_THROW_NOT_OK(i64builder.Finish(&i64array));

    arrow::StringBuilder strbuilder;
    PARQUET_THROW_NOT_OK(strbuilder.Append("一些"));
    PARQUET_THROW_NOT_OK(strbuilder.Append("字符串"));
    PARQUET_THROW_NOT_OK(strbuilder.Append("文本"));
    PARQUET_THROW_NOT_OK(strbuilder.Append("在"));
    PARQUET_THROW_NOT_OK(strbuilder.Append("这里~"));
    std::shared_ptr<arrow::Array> strarray;
    PARQUET_THROW_NOT_OK(strbuilder.Finish(&strarray));

    std::shared_ptr<arrow::Schema> schema = arrow::schema(
        {arrow::field("int", arrow::int64()), arrow::field("str", arrow::utf8())});

    return arrow::Table::Make(schema, {i64array, strarray});
}
```

然后我们在外部调用，生成`Parquet`文件：

```c++
void write_parquet_file(const arrow::Table &table)
{
    std::shared_ptr<arrow::io::FileOutputStream> outfile;

    PARQUET_ASSIGN_OR_THROW(
        outfile, arrow::io::FileOutputStream ::Open("test2.parquet", false));
    // 该函数调用的最后一个参数是parquet文件中RowGroup的大小。
    // 通常情况下，你会选择相当大的尺寸，但在本例中，我们使用一个小的值来拥有多个RowGroups。
    PARQUET_THROW_NOT_OK(
        parquet::arrow::WriteTable(table, arrow::default_memory_pool(), outfile, 3));
}

int main(int argc, char const *argv[])
{
    std::shared_ptr<arrow::Table> table = generate_table();
    write_parquet_file(*table);
    return 0;
}
```

#### 读Table数据

读的玩法就比较多了，可以整个文件都读下来，可以只读取其中部分（按行、按列、按行列），下面的例子就是一个很不错的说明：

##### 读取整个文件

一次性读取没什么好说的，Table数据从哪儿来就回那儿去。

```c++
// #2: 读取整个文件
void read_whole_file()
{
    std::cout << std::endl
              << "一次性读取 " << PARQUET_FILE_NAME << std::endl;
    std::shared_ptr<arrow::io::ReadableFile> infile;
    PARQUET_ASSIGN_OR_THROW(infile, arrow::io::ReadableFile::Open(PARQUET_FILE_NAME, arrow::default_memory_pool()));

    std::unique_ptr<parquet::arrow::FileReader> reader;
    PARQUET_THROW_NOT_OK(parquet::arrow::OpenFile(infile, arrow::default_memory_pool(), &reader));
    std::shared_ptr<arrow::Table> table;
    PARQUET_THROW_NOT_OK(reader->ReadTable(&table));
    std::cout << "=== " << __func__ << " ===" << std::endl;
    std::cout << table->ToString() << std::endl;
    std::cout << "已加载 " << table->num_rows() << " 行，" << table->num_columns() << " 列." << std::endl;
}
```

我们可以看到与写文件大差不大。

##### 只读一个RowGroup

起初我以为RowGroup是一个文件一个RowGroup，然后一个数据集被拆分成多个数据文件，看到这里我知道我错了，Arrow在数据文件内的这么一个RowGroup的概念有点类似于我们缓存IO时用的Buffer，你可以理解成为了避免频繁请求同时避免一次性大量IO等待而采取的先读个几千字节（实际上是按行的），这也就是写文件时定义好的RowGroup。

在限定读RowGroup时，只需要一个很简单的`reader->RowGroup(0)`，即可表示要获取第一个RowGroup。当然，如果希望读多个RowGroup，可以使用`reader->ReadRowGroups({rowgroups_idxs}, &table)`，在代码中被注释了，可以手动打开。

```c++
// #3: 从文件里只读一个RowGroup
void read_single_rowgroup()
{
    std::cout << std::endl
              << "只读取 " << PARQUET_FILE_NAME << " 中的第一个RowGroup" << std::endl;
    std::shared_ptr<arrow::io::ReadableFile> infile;
    PARQUET_ASSIGN_OR_THROW(infile, arrow::io::ReadableFile::Open(PARQUET_FILE_NAME, arrow::default_memory_pool()));

    std::unique_ptr<parquet::arrow::FileReader> reader;
    PARQUET_THROW_NOT_OK(parquet::arrow::OpenFile(infile, arrow::default_memory_pool(), &reader));
    std::shared_ptr<arrow::Table> table;
    PARQUET_THROW_NOT_OK(reader->RowGroup(0)->ReadTable(&table));
    // PARQUET_THROW_NOT_OK(reader->ReadRowGroups({0, 1}, &table));
    std::cout << "=== " << __func__ << " ===" << std::endl;
    std::cout << table->ToString() << std::endl;
    std::cout << "已加载 " << table->num_rows() << " 行，" << table->num_columns() << " 列." << std::endl;
}
```

##### 只读一列

与上面一样，可以选择一列`reader->ReadColumn(0, &array)`读取，不过我没有找到怎么读取多列，可能需要再探索一下。

```c++
// #4: 只读一列
void read_single_column()
{
    std::cout << std::endl
              << "只读取 " << PARQUET_FILE_NAME << " 中的第一列" << std::endl;
    std::shared_ptr<arrow::io::ReadableFile> infile;
    PARQUET_ASSIGN_OR_THROW(infile, arrow::io::ReadableFile::Open(PARQUET_FILE_NAME, arrow::default_memory_pool()));

    std::unique_ptr<parquet::arrow::FileReader> reader;
    PARQUET_THROW_NOT_OK(parquet::arrow::OpenFile(infile, arrow::default_memory_pool(), &reader));
    std::shared_ptr<arrow::ChunkedArray> array;
    PARQUET_THROW_NOT_OK(reader->ReadColumn(0, &array));

    std::cout << "=== " << __func__ << " ===" << std::endl;
    std::cout << array->ToString() << std::endl;
    std::cout << "已加载 " << array->length() << " 行." << std::endl;
}
```

##### 只读取一个RowGroup的一列

好了，范围更小了，不再作过多解释，上代码吧：

```c++
// #5: 只读第一个RowGroup的第一列
void read_single_column_chunk()
{
    std::cout << std::endl
              << "只读取 " << PARQUET_FILE_NAME << " 中的第一个RowGroup的第一列" << std::endl;
    std::shared_ptr<arrow::io::ReadableFile> infile;
    PARQUET_ASSIGN_OR_THROW(infile, arrow::io::ReadableFile::Open(PARQUET_FILE_NAME, arrow::default_memory_pool()));

    std::unique_ptr<parquet::arrow::FileReader> reader;
    PARQUET_THROW_NOT_OK(parquet::arrow::OpenFile(infile, arrow::default_memory_pool(), &reader));
    std::shared_ptr<arrow::ChunkedArray> array;
    PARQUET_THROW_NOT_OK(reader->RowGroup(0)->Column(0)->Read(&array));
    std::cout << "=== " << __func__ << " ===" << std::endl;
    std::cout << array->ToString() << std::endl;
    std::cout << "已加载 " << array->length() << " 行." << std::endl;
}
```

### 读取分区后的数据集

> TODO: 本节可能需要Hadoop才能生成示例中的文件，故暂不复现。

## Arrow Flight

Arrow Flight是一个针对tabular数据集优化的RPC库。

> [原文](https://arrow.apache.org/cookbook/cpp/flight.html)
