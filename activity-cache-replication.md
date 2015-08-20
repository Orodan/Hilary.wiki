If there is a communications fault for the master redis instance, normally activity-cache0, haproxy will automatically start using the slave, activity-cache1. However when the redis master re-joins the cluster haproxy does not switch back to the master.

This procedure should reset the slave-master setup to normal, activity-cache0=master (now called 0) and activity-cache1=slave (now called 1).

Obviously check the for the private IPs of activity-cache{0,1} in case they've changed for some reason.

1. first swap master/slave relationship;<br>
    # on 1...<br>
    redis-cli slaveof no one<br>
    # on 0...<br>
    redis-cli slaveof 10.224.14.104 6379<br>
    redis-cli sync<br>
2. wait until replication is normalized<br>
    # on 0<br>
    redis-cli info | grep master_<br>
    # if master_sync_in_progress=0 then no sync is in progress<br>
    # if master_last_io_seconds_ago>0 but only a few seconds then a sync has been done recently<br>
    # A better definitive check would be nice<br>
3. swap master/slave back again<br>
    # on 0...<br>
    redis-cli slaveof no one<br>
    # on 1...<br>
    redis-cli slaveof 10.224.14.103 6379<br>
    redis-cli sync<br>
4. reload haproxy<br>
    # on proxy0...<br>
    oldpid=$(ps -A | awk '/redis/ { print $1 }')<br>
    service haproxy reload<br>
    kill $oldpid<br>

Checking the activity cache is easy, log in and upload a doc and it should appear in your activity stream.
