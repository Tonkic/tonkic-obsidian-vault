为了解决Redis Cluster水平扩展时,数据的移动问题

具体的公式：`CRC16(key) % 16384`

Redis Cluster 默认均衡的是哈希槽的数量，而不是实际数据量。