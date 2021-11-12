--查看数据库对象
--r=普通表,i=索引,S=序列,v=视图,m=物化视图,c=复合类型,t=TOAST表,f=外部表
select * from pg_class where relkind='S';
--查看数据库配置
select * from pg_settings where name like '%isolation%';