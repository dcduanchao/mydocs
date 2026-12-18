# 回退最后一次提交，保留代码
git reset --soft HEAD~1

# 手动修改代码，删除敏感信息

# 重新暂存修改
git add .

# 重新提交
git commit -m "修改配置，移除敏感信息"

# 推送
git push