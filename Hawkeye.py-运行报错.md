看下日志
日志位置:
```
./Hawkeye.log
/var/log/supervisor/*
```

```
docker exec xxx tail -f Hawkeye.log
docker exec xxx tail -f /var/log/supervisor/*
```