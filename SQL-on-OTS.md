
## GetRow

```protobuf
message GetRowRequest {
    required string table_name = 1;
    repeated Column primary_key = 2;
    repeated string columns_to_get = 3;
    optional ColumnCondition filter = 4;
}
```
=>

```sql
SELECT attr1, attr2, attr3 FROM table WHERE pk1 = ? and pk2 = ? and pk3 = ? and pk4 = ?
```

API design:
```js
ots.query(sql, filter);
```

## CreateTable

```protobuf
message CreateTableRequest {
    required TableMeta table_meta = 1;
    required ReservedThroughput reserved_throughput = 2;
}

message TableMeta {
    required string table_name = 1;
    repeated ColumnSchema primary_key = 2;
}

message ColumnSchema {
    required string name = 1;
    required ColumnType type = 2;
}

enum ColumnType {
    INF_MIN = 0;
    INF_MAX = 1;
    INTEGER = 2;
    STRING = 3;
    BOOLEAN = 4;
    DOUBLE = 5;
    BINARY = 6;
}

message ReservedThroughput {
    required CapacityUnit capacity_unit = 1;
}

message CapacityUnit {
    optional int32 read = 1;
    optional int32 write = 2;
}
```

```sql
CREATE TABLE tbl {
  pk1 type,
  pk2 type,
  pk3 type,
  ...
}
```

## ListTable

```protobuf
message ListTableRequest {
}
```
=>
```sql
show tables
```

API design:

```js
ots.query('show tables');
```

## DescribeTable

```sql
desc tbl
```

```js
ots.query('desc tbl');
```