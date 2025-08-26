Welcome to the ckb-explorer wiki!
`# 第一步：在容器内生成SQL文件
docker exec -t 8b51c92baf09 pg_dump -U postgres --schema-only --no-privileges --no-owner -f /tmp/structure.sql ckb_explorer_dev

# 第二步：将文件复制到宿主机
docker cp 8b51c92baf09:/tmp/structure.sql /Users/u2/ckb-explorer/db/structure.sql

# （可选）第三步：清理容器内的临时文件
docker exec 8b51c92baf09 rm /tmp/structure.sql`