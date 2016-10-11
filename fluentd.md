添加 fluentd 配置文件

```sh
# vi /etc/td-agent/td-agent.conf
# vi /etc/fluent/fluent.conf

<source>
  @type tail
  @id ramjet-log
  @label @ramjet
  path /var/log/supervisor/ramjet.log
  pos_file /var/lib/fluentd/ramjet-log.log.posg
  tag ramjet.log

  2016-10-11 15:39:42,819 - ramjet-driver.tasks.heart - INFO - tasks heart!
  
  format /^(?<time>[^,]+),\d{3} - ramjet-driver\.(?<task>[^ ]+) - (?<level>[^ ]+) - (?<message>.*)$/
  time_format %Y-%m-%d %H:%M:%S
</source>

<source>
  @type tail
  @id ramjet-error
  @label @ramjet
  path /var/log/supervisor/ramjet.err
  pos_file /var/lib/fluentd/ramjet-error.log.posg
  tag ramjet.error
  format /^(?<time>[^,]+),\d{3} - ramjet-driver\.(?<task>[^ ]+) - (?<level>[^ ]+) - (?<message>.*)$/
  time_format %Y-%m-%d %H:%M:%S
</source>

<label @ramjet>
  <match ramjet.log>
    @type mongo
    database logs
    collection ramjet_log
    host 10.47.12.119
    port 27016

    time_key time
    flush_interval 10s
  </match>
  <match ramjet.error>
    @type mongo
    database logs
    collection ramjet_error
    host 10.47.12.119
    port 27016

    time_key time
    flush_interval 10s
  </match>
</label>
```