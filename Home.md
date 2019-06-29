购买接口套餐后，iiiLab会分配一个client（客户ID）和一个clientSecretKey（客户密钥）给您，接口参数里签名sign值的计算方式为：

sign = md5(link + timestamp + clientSecretKey)
