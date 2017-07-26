In all of the below commands it is assumed that database is at localhost. To connect to database at other server add to the parameters: --host <hostname>:<port>. You may also specify other filename for the file on local filesystem than filename used in mongo by specifying --local <local_filename>.

### Listing available files

To list available files for use as input run:
<pre>
mongofiles --db hive-dataserver -u hive-dataserver -p hive-dataserver --authenticationDatabase admin list
</pre>

### Adding file

To add file run:
<pre>
mongofiles --db hive-dataserver -u hive-dataserver -p hive-dataserver --authenticationDatabase admin put <filename>
</pre>

### Retrieving file

To retrieve file from database run:
<pre>
mongofiles --db hive-dataserver -u hive-dataserver -p hive-dataserver --authenticationDatabase admin get <filename>
</pre>

### Deleting file

To delete file from database run:
<pre>
mongofiles --db hive-dataserver -u hive-dataserver -p hive-dataserver --authenticationDatabase admin delete <filename>
</pre>
It is especially useful for removing output files as each consecutive run creates output file with the same name.
