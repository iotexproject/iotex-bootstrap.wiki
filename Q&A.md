### Q1: How to save node log into a file?

```bash
docker logs [container_name] --tail [num of line, e.g. 3000] > output.log
# for example, sudo docker logs c5 --tail 3000 > output.log
```

### Q2: How to download snapshot?

Please refer [here](https://github.com/iotexproject/iotex-bootstrap#mainnet), Step 4.