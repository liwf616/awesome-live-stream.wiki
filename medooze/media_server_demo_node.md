## 1. 安装前环境准备

```
# 更新npm源
npm config set registry https://registry.npm.taobao.org

# 安装nodejs
sudo apt-get install nodejs

# 查看node的版本
➜  ~  node -v
v8.10.0

```

## 2.安装

```
git clone https://github.com/medooze/media-server-demo-node.git

cd  media-server-demo-node

npm install

```

## 3. 运行

```
node index.js <ip>

```

## 4. Demo

---

**SVC Layer selection**

在浏览器输入：`https://ip:8000/svc/`

---

**Recording**

在浏览器输入：`https://ip:8000/rec/`

---

**Broadcasting**

在浏览器输入：`https://ip:8000/broadcast/`

---

**Simulcat**

在浏览器输入：`https://ip:8000/simulcast/`

---


## 文章参考

1. [media-server-demo-node](https://github.com/medooze/media-server-demo-node)