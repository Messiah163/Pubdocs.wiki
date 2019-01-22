Welcome to the Pubdocs wiki!
# MaxCompute
## 1. 概述
MaxCompute采用`Hive SQL`语法兼容SQL，并且提供一些基础的函数，也可以自己编写`UDF`（User-Defined Function）、`UDAF`（User- Defined Aggregation Function）和`UDTF`（User-Defined Table-Generating Function），[官方文档地址](https://help.aliyun.com/product/27797.html)，[MaxCompute的HQL语法与其他SQL语法的差异](https://help.aliyun.com/document_detail/54051.html)，MaxCompute的IDE界面有很多配置帮助信息可以点击`?`获取，附上[阿里云DataWorks套件文档](https://help.aliyun.com/product/30254.html)（`Hive SQL`支持的数据格式：`TINYINT`，`SMALLINT`，`INT`，`BIGINT`，`FLOAT`，`DOUBLE`，`DECIMAL`，`VARCHAR`，`STRING`，`BINARY`，`DATETIME`，`TIMESTAMP`，`BOOLEAN`，`ARRAY`，`MAP`，`STRUCT`）

## 2. 表命名规范
如o_ms_lp_user（ods层mysql数据库le_public源库的user表）；m_ul_appoint_log（中间层user_library业务项目的appoint预约日志）

|数据层|命名规范|备注|
|----|----|----|
|源数据（ODS）|层级缩写 _ 数据库类型缩写 _ 源库缩写 _ 表名|维度表加后缀`_dim`以示区分|
|中间层（DWD、DWS）|层级缩写 _ 业务缩写 _ 表名|维度表加后缀`_dim`以示区分|
|结果层（RPT）|层级缩写 _ 应用缩写 _ 表名|维度表加后缀`_dim`以示区分|

P.S. ：没有源库的表，比如excel导入，源库缩写统一用lp（le_public）代替，码表和公共的维度表加`_dim`后缀（一些基础信息表，比如user，store，coach作为业务全量表，不需要加`_dim`）

|数据库类型|缩写|
|----|----|
|mysql|ms|
|mongo|mg|
|excel|ex|
|gio|gi|

|源库|缩写|
|----|----|
|le_public|lp|
|leoao|le|

|数据层级|缩写|
|----|----|
|源数据（ODS）|o|
|中间层（DWD、DWS）|m|
|结果层（ADS）|r|

注意：

1. 表名必须使用英文，单词之间必须使用下划线分隔，如，user_info（用户信息表），不得写成userinfo，不得写成user_xinxi
2. 严格按照以上规则执行，建表过程出现命名不规范的，必须重新建表补数据

## 3. 数据开发规范
### 3.1 DDL规范
#### 3.1.1 `T+1`表

```sql
CREATE TABLE IF NOT EXISTS m_ul_ground_info (
        store_id BIGINT COMMENT '门店ID',
        store_name STRING COMMENT '门店名称',
        store_address STRING COMMENT '门店地址',
        province STRING COMMENT '省份',
        city STRING COMMENT '城市',
        district STRING COMMENT '区县',
        start_business_time DATETIME COMMENT '开业时间',
        standard_area BIGINT COMMENT '标准面积,平方米',
        contract_area BIGINT COMMENT '合同面积,平方米',
        store_theme STRING COMMENT '场馆主题,prop_item_cfg表的store.store_theme',  ——字段中文解释、字段值含义解释（需要关联哪张表获得）
        active_status STRING COMMENT '营业状态',
        store_ground_id BIGINT COMMENT '场地ID',
        store_ground_name STRING COMMENT '场地名称',
        usable_area BIGINT COMMENT '使用面积,平方米',  ——字段中文解释、字段值的单位
        area_type BIGINT COMMENT '空间类型',
        func_type BIGINT COMMENT '功能类型',
        is_public_area BIGINT COMMENT '是否公共区域,1:公共区域,0:独立区域(单次授课锁定)',  ——字段中文解释、字段值含义解释（直接写出值对应的中文含义）
        is_active BIGINT COMMENT '是否可用,1:可用,0:不可用',
        created_at DATETIME COMMENT '创建时间',
        updated_at DATETIME COMMENT '更新时间'
        )
    COMMENT '门店场地信息详情'  ——表内容的描述
    PARTITIONED BY (pt BIGINT COMMENT 'T+1更新,全量表'); ——表类型和更新频率描述
    LIFECYCLE 8; ——设定报表生命周期，T+1表一般为8
```

#### 3.1.2 `H+1`表

```sql
CREATE TABLE o_mg_lp_user_user_source_tag_h ( ——需要在表名加后缀_h用于标识是H+1表
	id BIGINT COMMENT 'id',
	class STRING COMMENT 'java类',
	user_id STRING COMMENT '用户id',
	source_info STRING COMMENT '来源信息（平台类型-平台来源;投放方式-投放渠道;活动类型-活动id;城市-门店.推荐人）',
	ctime BIGINT COMMENT '创建时间'
) 
    COMMENT '用户活动来源监控表'
    PARTITIONED BY (pt BIGINT COMMENT 'H+1更新，全量表',hour BIGINT) ——需要有小时分区hour
    LIFECYCLE 2; ——设定报表生命周期，H+1表一般为2
```

#### 3.1.3 数据格式
1. 时间格式：`yyyy-mm-dd hh:mi:ss`为`DATETIME`，`yyyy-mm-dd`为`STRING`，`yyyymmdd`和`时间戳`为`BIGINT`
2. ID字段：id，user_id，coach_id，store_id，ground_id，schedule_id，class_id……，一般`自增主键`为`BIGINT`，大部分`ID`类型的字段存储的是`纯数字`则设置为`BIGINT`，少部分`ID`或者`NO`存储的是`字母+数字`则设置为`STRING`，在设置字段数据格式的时候一定要弄清楚源表里面的字段到底存储的是什么类型的数据（源表的数据格式可能设置的也是错的，此时需要CAST源表数据格式，这是一种修正手段，确保下游数据格式的一致性），P.S.：user_id设置为`STRING`和`BIGINT`都是可以的，因为未来可能有第三方引入的user_id会是字符型的
3. Name字段：通常有中英文描述的字段都设置成`STRING`
4. Status字段：一般为`0`和`1`，设置为`INT`，有时候会遇到`True`和`False`，则需要把`True`和`False`转换为`0`和`1`，一般可以枚举的状态值，都尽量转换成数字类型，便于下游的统一处理
5. 统计字段：会涉及到小数，精度要求低的用`DOUBLE`,精度要求高的用`DECIMAL`，大部分情况下`DOUBLE`足够，极少部分涉及到财务数据和银行流水的才需要高精度的`DECIMAL`

### 3.2 SQL规范：编写完SQL务必点击格式化进行排版后再保存提交

```sql
INSERT OVERWRITE TABLE m_ul_ground_info PARTITION (pt=${bdp.system.bizdate}) ——一般情况下使用INSERT OVERWRITE进行覆盖操作，必须要加分区（pt 或者 ds）
    select
    t1.store_id,
    t2.store_name,
    t2.store_address,
    t2.province,
    t2.city,
    t2.district,
    t2.start_business_time,
    t2.standard_area,
    t2.contract_area,
    t2.store_theme,
    t2.active_status,
    t1.store_ground_id,
    t1.store_ground_name,
    t1.usable_area,
    t1.area_type,
    t1.func_type,
    t1.is_public_area,
    t1.is_active,
    t1.created_at,
    t1.updated_at
    from(
        select
        store_id,
        id as store_ground_id,
        ground_name as store_ground_name,
        usable_area,
        area_type,
        func_type,
        is_public_area,
        is_active,
        created_at,
        updated_at
        from ul_le_public_ground_store_ground_dim
        where pt=${bizdate} ——where条件里面必须要有分区，否则ODPS会报错，自定义参数设置为：bizdate=$bizdate
        and is_del=0
        group by ——使用group by进行去重，会比distinct去重的效率高开销小，很多原始表没有去重，要注意去重后再join
        store_id,
        id,
        ground_name,
        usable_area,
        area_type,
        func_type,
        is_public_area,
        is_active,
        is_del,
        created_at,
        updated_at
        ) t1
    left outer join(
        select
        store_id,
        store_name,
        address as store_address,
        province,
        city,
        district,
        start_business_time,
        standard_area,
        contract_area,
        store_theme,
        active_status
        from ul_store_base_info_dim
        where pt=${bizdate} ——自定义参数设置为：bizdate=$bizdate
        group by
        store_id,
        store_name,
        address,
        province,
        city,
        district,
        start_business_time,
        standard_area,
        contract_area,
        store_theme,
        active_status
        ) t2 on t1.store_id=t2.store_id;
```

注意：
1. 字段名必须使用英文，单词之间必须使用下划线分隔，如，scan_cnt（扫码次数），不得写成scancnt，不得写成saomacishu
2. 严格按照以上规则执行，若出现字段名称和注释不规范的，表责任人需要按照规范进行修正后再上线调度

### 3.3 常用SQL：
1. 删除报表：`DROP TABLE table_name`
2. 删除分区：`ALTER TABLE table_name DROP IF EXISTS PARTITION (pt='pt_value')`
3. 覆盖分区：`T+1`表：`INSERT OVERWRITE TABLE table_name PARTITION(pt=${bizdate})`，`H+1`表：`INSERT OVERWRITE TABLE table_name_h PARTITION(pt=${date},hour=${hour})`
4. 分区取数：`SELECT * FROM table_name WHERE pt=${bdp.system.bizdate}`
5. 增加字段：`ALTER TABLE table_name ADD COLUMNS (is_odps BIGINT COMMENT '是否ODPS策略风控')`（注意：在MaxCompute里面字段的顺序不可以通过SQL改变，增加的字段默认在最后一列）

### 3.4 一些SQL技巧：持续更新……

### 3.5 数据清洗技巧：
1. 0是有具体业务含义的，如果没有业务含义的0或者其他类型的空值，统一转换为`null`，以避免下游表关联的时候分不清不同空值的业务含义

## 4. 数据同步规范
### 4.1 向导模式
1. 数据源：选择数据库类型和库名，默认用系统自动生成的`odps_first`作为ODPS的数据源，其他数据源同一个库不要建立多个数据源，库和数据源保证一对一关系，否则会增加管理和理解成本，如果没有来源端的数据源，可以点击`添加数据源+`进行新建，如果没有写入端的数据源可以通过`一键生成目标表`直接写建表语句进行新建
2. 表：选定数据源后就可以搜索到相应的数据表
3. 数据过滤：通过一段SQL语句进行来源端数据的预处理

    |同步类型|数据过滤语句|备注|
    |----|----|----|
    |增量同步|`date_format(idx_date,'%Y%m%d')=${bizdate}`|获取业务日期当天数据，自定义参数设置为：`bizdate=$bizdate`|
    |全量同步|-|-|

4. 切分键：来源端数据源的切分键设置，用于分布式系统的报表拆分，建议使用主键，不同的报表情况不同，需要按实际情况处理
5. 分区信息：写入端数据源的分区设置，`T+1`表：`pt=${bizdate}`（自定义参数设置为：`bizdate=$bizdate`），`H+1`表：`pt=${date} hour=${hour}`（自定义参数设置为：`date=$[yyyymmdd] hour=$[hh24]`）
6. 清理规则：写入前清理该分区已有数据（`Insert Overwrite`），一般来说都是覆盖型数据同步，极少有追加同步的任务，遇到追加同步的任务，请必须组内讨论后执行，否则会造成数据冗余
7. 空字符串作为null：大部分报表在此项勾选`是`，即把空字符串都处理成`null`，避免一些特殊字符造成运行报错
8. 数据预览：配置完来源端和写入端数据源后，可以点击数据预览来进行预览
9. 字段映射：一般选择同名映射，因字段名称不一致而映射不了的，可以手工映射，如果使用同行映射务必保证报表的字段顺序一致，否则就会映射错误，因此不推荐使用同行映射
10. DMU：一般设为`1`，DMU设置越高，消耗的资源越多，成本也就越高，特别重要且需要保证产出效率的任务可以设置为`3`
11. 作业并发数：一般设为`2`，因为就算设置了高并发，服务器资源不够，还是无法保证高效并行的运行，我们当前的服务器资源有限，并且数据量不是很大，2个并发量够用
12. 同步速率：一般设为不限流，对于某些资源消耗特别大的报表（如：分库分表），需要设置限流比如`1MB/s`，以避免大表短时间内开销完所有服务器资源而阻塞了其他报表的运行
13. 错误记录数：默认允许脏数据，大部分数据同步任务都默认容忍脏数据，但特殊情况需要特殊处理，可以设置超过`n`条任务自动结束
14. 任务资源组：一般选择默认资源组，部分分库分表需要选择`test_resource`资源组（因为网络不通）

### 4.2 脚本模式

```json
{
    "configuration": {
        "reader": { \\来源端
            "plugin": "mysql", \\数据库类型
            "parameter": {
                "datasource": "leoao_data", \\数据源
                "column": [ \\需要同步的列
                    "*"
                ],
                "where": "idx_date>='2015-01-01'", \\前置过滤条件
                "splitPk": "id", \\切分键
                "table": "appoint" \\需要同步的来源表
            }
        },
        "writer": { \\写入端
            "plugin": "odps", \\数据库类型
            "parameter": {
                "partition": "pt=${bizdate}", \\分区设置，如果是小时表配置为："pt=${date},hour=${hour}"
                "truncate": true, \\写入前是否清空
                "compress": false, \\是否压缩数据
                "datasource": "odps_first", \\数据源
                "column": [ \\需要同步的列
                    "*"
                ],
                "emptyAsNull": true, \\空值是否处理成null
                "table": "o_ms_le_data_appoint" \\需要同步的写入表
            }
        },
        "setting": {
            "errorLimit": {}, \\脏数据条数限制
            "speed": {
                "throttle": false, \\是否限流
                "concurrent": 6, \\并发量
                "mbps": 1, \\同步速度
                "dmu": 3 \\使用DMU数
            }
        }
    },
    "type": "job",
    "steps": [],
    "version": "1.0",
    "order": {
        "hops": []
    },
    "setting": {
        "speed": {}
    }
}
```

P.S.：修改同步任务后，需考虑是否要清除历史同步的数据，以免出现数据冗余和数据漂移，任务保存并提交后，需自己测试运行一下，校验数据的准确性后，才可以上线使用

### 4.3 数据导入
1. 选择文件：本地`CSV`文件，`UTF-8`格式，分区视情况看可以选择设置或者不设置，如果设置分区则 `pt=业务日期` （如，20180608，通常情况下取导入当天的日期），另外也支持txt和log文件
2. 分隔符号：`CSV`文件的分隔符一般是`逗号`或者`TAB`
3. 原始字符集：选择`UTF-8`，特殊格式的文件请选择对应的字符集
4. 导入起始行：默认=`1`
5. 首行为标题：`CSV`文件里面的首行为标题行的时候则需要勾选上
6. 导入至表：搜索查找需要导入的目标表，如果没有对应表，需要用建表语句新建表（注意字段格式）
7. 字段匹配：按位置匹配（要确保`CSV`文件的字段顺序和目标表字段顺序一致，不推荐使用），按名称匹配（根据字段名称进行映射，推荐使用），在无法映射的时候可以使用手工映射，务必要校验确认字段映射关系的正确性

## 5. 任务调度规范
### 5.1 调度配置：

1. 节点名：按照表命名规范来，节点名称要和报表名称一致（如果是把MaxCompute报表同步到其他数据库的任务，这些同步任务需要把报表名称的前缀改为`s_`以示区别）
2. 责任人：调度任务的责任人是可以在此修改的
3. 描述：需要填写清楚报表的大致内容和所属业务，便于使用方理解，降低咨询成本
4. 参数：`T+1`表填入：`bizdate=$bizdate`（T+1表里面按天分区的自定义参数名请使用`bizdate`），`H+1`表填入：`bizdate=$bizdate date=$[yyyymmdd] hour=$[hh24]`（H+1表里面按天分区和小时分区的自定义参数名请使用`date`和`hour`）
5. 生成实例方式：T+1次日生成（是指要到第二天才会生成周期调度的实例并开始运行），发布后即时生成（任务发布后立刻生成周期调度的实例并开始调度）
6. 时间属性：正常调度（是指正常执行任务里面的代码），空跑调度（是指不执行任务里面的代码，到运行周期和时间后直接置成功）
7. 出错重试：默认勾选上，降低运维成本
8. 生效日期：默认都是从`1970-01-01~9999-01-01`，一般情况下可以不改
9. 暂停调度：如果任务暂时不需要调度了，可以勾选暂停调度来冻结任务，但是冻结后的任务下游不可以设置依赖表，因为依赖冻结任务的报表都不会再运行
10. 调度周期：按照实际情况处理（分钟、小时、日、周、月），当前的任务一般都是T+1（日）、H+1（小时）
11. 定时调度：周期任务一般都要勾选定时调度
12. 具体时间：T+1任务都在`00:00`点启动（除非需要错峰调度，可以特殊配置调度时间，或者依赖不同时间启动的虚节点），H+1任务都在`00:30~23:59`，每隔`1`小时调度一次（每个小时半点启动是为了和T+1任务以及其他任务错峰，这些都是可以视具体情况进行调整的）
13. 依赖上一周期：如果对上一周期的结果产出没有依赖则不需要勾选，但如果本周期的结果依赖于上一周期的结果则必须勾选上，通常情况下默认不要勾选，以避免因为上一周期的报错而影响下一周期的任务启动
14. 自动解析：尽量不要用自动解析来配置调度依赖，因为如果SQL代码里面引用了冻结表，那么自动解析就会自动依赖上冻结表而造成下游任务无法启动，同时MaxCompute的自动解析还是有些小BUG和用户体验不到位的地方，当前还是不要使用，但是可以利用自动解析来临时查看一下，上游表有哪些，便于自己配置依赖关系的时候不要漏配置
15. 依赖的上游节点：可以输入表名进行查询配置，也可以点击自动推荐来查询SQL代码里面引用的所有上游表，使用工作空间根节点（如`leoao_test_odps_root`）这个功能一般不使用，还是自己设置几个虚节点来控制调度比较靠谱，一些最底层的虚节点是可以挂在工作空间根节点上的；父节点输出名称为节点输出编号，父节点输出表名需要自己填写（带上工作空间前缀，如`leoao_test_odps.`），节点名会自动解析出来，父节点ID会自动生成，责任人会自动显示父节点的责任人，来源都是手工添加（如果出现自动解析来源的，说明上面勾选了自动解析，则需要取消自动解析）

    |父节点输出名称|父节点输出表名|节点名|父节点ID|责任人|来源|
    |----|----|----|----|----|----|
    |`leoao_test_odps. 500055511_out`|`leoao_test_odps. m_order_base_info`|`m_order_base_info`|700001880905|huangmiao|手动添加|
    |`leoao_test_odps. 500048020_out`|`leoao_test_odps. lefit_res_start`|`lefit_res_start`|700001873627|lihuajing|手动添加|

16. 本节点的输出：使用系统默认添加的来源，输出名称为节点输出编号，输出表名需要自己填选（带上工作空间前缀，如`leoao_test_odps.`）下游节点名称和下游节点ID会自动生成，责任人自动展示本节点责任人，来源为系统默认添加（如果出现手工添加的需要删除掉，为了避免手工添加的和系统默认添加的出现重复和冲突）

    |输出名称|输出表名|下游节点名称|下游节点ID|责任人|来源|
    |----|----|----|----|----|----|
    |`leoao_test_odps. 500063714_out`|`leoao_test_odps. m_user_activity_behavior_detail_record_h`| `m_user_activity_store_detail_h`|700001886499|lihuajing|系统默认添加|

17. 节点上下文：对于输入节点和输出节点可以配置一些参数，暂时不太用得到
18. 虚节点的应用：虚节点一般是用于批量启动重跑任务或者回补下游数据，目前我们设置的虚节点有以下几个，`lefit_root_start`（所有从其他数据库同步到MaxCompute的同步任务，即前缀为`o_`的任务都挂在该虚节点下），`lefit_etl_start`（所有数据库的中间表，即前缀为`m_`的任务都挂在该虚节点下），`lefit_res_start`（所有数据库的结果表，即前缀为“r_”的任务都挂在该虚节点下），`lefit_hour_start`（所有小时调度的报表，即后缀为`_h`的任务都挂在该虚节点下），`lefit_risk_start`(所有风控项目相关的报表，都挂在该虚节点下），虚节点的设置和依赖配置可以方便的重跑和回补该虚节点下面的所有调度任务，提高运维效率（无需人工查找需要重跑和回补的报表），降低计算成本（出现故障的时候，只需要局部重跑和回补即可，不需要整个数据库的报表都重新运行）

## 6. 报表配置规范
### 6.1 主题和层级配置
主题会作为`表管理`TAB的报表目录树而存在，层级主要是报表的物理模型设计

|一级主题|二级主题|备注|
|----|----|----|
|数据同步|源库同步|从开发源库同步数据到MaxCompute|
|数据同步|数仓同步|从MaxCompute同步数据到数仓MySQL库|
|数据处理||主要指中间层处理|
|数据应用||主要指结果表开发|
|项目开发||具体的产品和项目开发|

|层级|说明|
|----|----|
|ODS|源数据|
|DWD|中间层-明细|
|DWS|中间层-汇总|
|RPT|结果层|

### 6.2 表管理配置
1. 报表操作  
1）DDL模式：自动生成报表的DDL语句，并且可以通过修改DDL语句改变表管理配置（不建议通过DDL语句直接修改表管理配置，因为这个操作是覆盖型的，有很多配置项还是无法通过DDL去修改）  
2）从生产环境加载：把生产环境的表管理配置信息加载过来并覆盖当前配置  
3）提交到生产环境：把表管理配置的最新状态发布到生产环境（如果修改了字段类型和主键，是需要删除报表，重新建表，才能提交的）  

2. 基础属性  
1）中文名：统一命名为`XXX表`，简单描述即可  
2）一级主题/二级主题：根据报表实际情况选择即可  
3）描述：可以复制中文名，根据实际情况，可以增加一些描述信息，便于使用者更清晰的了解报表内容  

3. 物理模型设计  
1）分区类型：分区表 OR 非分区表，根据报表实际情况选择即可  
2）生命周期：`T+1`全量表=8天，`H+1`全量表=2天，`T+1`增量表=永久，`H+1`增量表=永久，永久存储的报表后期还可以做一些存储优化  
3）层级：根据报表实际情况选择即可，该层级只是物理模型设计标签，不会影响报表本身和报表目录  
4）物理分类：暂时不用  
5）表类型：默认是内部表，当前还不存在外部表  

4. 表结构设计  
1）添加字段：报表新增字段，尽量使用`表结构设计`的`添加字段`操作，同时配置好字段类型和描述等信息  
2）上移/下移：除非是新建报表，否则不要使用`上移`和`下移`操作，因为分布式计算系统报表字段的顺序改变，就需要删除报表重新建表的  
3）编辑/保存/取消：可以修改字段名、字段类型、描述、主键等，除了描述之外，其他报表信息修改，都是需要删除报表重新建表的  
4）删除字段：删除字段也是需要删除报表重新建表的（因为删除字段可能会影响报表字段顺序）  

5. 添加分区  
1）`T+1`表，分区为`pt`,字段类型为`BIGINT`，描述为`T+1，全量或者增量`  
2）`H+1`表，分区为`pt`和`hour`,字段类型为`BIGINT`，描述为`H+1，全量或者增量`  

## 7. DQC检测
### 7.1 Data Profile SQL

```sql
--表行数(校验同步前后有没有丢失或者冗余数据)--
select
count(*) as table_cnt
from table_name
where pt=${bizdate}
;
--分组组数(校验枚举字段是否跟源表注释一致)--
select
distinct
column_name
from table_name
where pt=${bizdate}
;
--每组计数(校验枚举字段每组行数及分布)--
select
column_name
count(*) as column_cnt
from table_name
where pt=${bizdate}
group by
column_name
;
--空值&唯一值&非空值&总行数(校验字段空值评估字段的可用性)--
select
count(distinct case when (column_name is null or trim(column_name)='') then column_name end) as column_null_cnt
,count(distinct column_name) as column_uniq_cnt
,count(column_name) as column_total_cnt
,count(*) as column_all_cnt
from table_name
where pt=${bizdate}
;
--最大值&最小值&平均值&汇总值(校验数值型结果字段的可靠性)--
select
max(column_name) as column_max
,min(column_name) as column_min
,avg(column_name) as column_avg
,sum(column_name) as column_sum
from table_name
where pt=${bizdate}
;
--数据格式--
select
count(case when column_name like 'regular expression' then column_name else null end) as column_regexp_cnt
from table_name
where pt=${bizdate}
;
```
