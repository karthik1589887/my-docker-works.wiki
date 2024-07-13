## Docker container command for prometheus:
```bash
sudo docker container run -i -t --rm \
-v /home/vagrant/prometheus/server.conf:/etc/supervisord.conf \
-v /home/vagrant/prometheus/supervisor.ini:/opt/prometheus/system/supervisor.ini \
-p 9090:9090 \
--entrypoint /usr/bin/supervisord \
karthik2502/prometheus_supervisor:v2.53.0 \
-c /etc/supervisord.conf
```