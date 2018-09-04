1、ojdbc8.jar不支持oracle 9i,支持oracle 11g 
<pre><code>ResultSet rs = pstmt.executeQuery();
            ResultSetMetaData resultSetMetaData = rs.getMetaData();
            int num = resultSetMetaData.getColumnCount();
            String column = resultSetMetaData.getColumnName(1);
            System.out.println(column);
            while (rs.next()) {
                String name = rs.getString(column);
                System.out.println(name);//ojdc8连接oracle 9i 此name永远为"",无论通过getString(String)or getString(Integer)
            }
</pre></code>
2、慎用spring.jpa.generate-ddl=true
在hibernate中 开启此开关会找出当前所有的用户表，进行比对，尤其在oracle中，如果一个用户权限过大，则会查出多张表，具体参考：
org.hibernate.tool.schema.extract.internal.SequenceInformationExtractorLegacyImpl
<pre><code>
public Iterable<SequenceInformation> extractMetadata(ExtractionContext extractionContext) throws SQLException {
        String lookupSql = extractionContext.getJdbcEnvironment().getDialect().getQuerySequencesString();
        if (lookupSql == null) {
            return SequenceInformationExtractorNoOpImpl.INSTANCE.extractMetadata(extractionContext);
        } else {
            IdentifierHelper identifierHelper = extractionContext.getJdbcEnvironment().getIdentifierHelper();
            Statement statement = extractionContext.getJdbcConnection().createStatement();

            try {
                ResultSet resultSet = statement.executeQuery(lookupSql);

                try {
                    ArrayList sequenceInformationList = new ArrayList();

                    while(resultSet.next()) {
                        sequenceInformationList.add(new SequenceInformationImpl(new QualifiedSequenceName((Identifier)null, (Identifier)null, identifierHelper.toIdentifier(resultSet.getString(1))), -1));
                    }

                    ArrayList var7 = sequenceInformationList;
                    return var7;
                } finally {
                    try {
                        resultSet.close();
                    } catch (SQLException var25) {
                        ;
                    }

                }
            } finally {
                try {
                    statement.close();
                } catch (SQLException var24) {
                    ;
                }

            }
        }
    }
</code></pre>
在上面代码中，如果generate-ddl=false则lookupSql=null,否则为具体的查询sql，在oracle中示例
<pre><code>
select sequence_name from all_sequences  
 union select synonym_name   from all_synonyms us, 
 all_sequences asq  where asq.sequence_name = us.table_name    and asq.sequence_owner = us.table_owner
</code></pre>
如果一个用户权限很大，能看到所有表，则会导致hibernate启动要消耗很长的时间，本人经历过11万的表数据，导致服务器启动过长，以为卡住了