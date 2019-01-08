# media-server-demo-node 安装步骤

## 1. 更新npm源

```
npm config set registry https://registry.npm.taobao.org
```

## 2. 安装node

```

# 查看node的版本

➜  ~  node -v
v8.10.0

```

## 3.安装

```
git clone https://github.com/medooze/media-server-demo-node.git

cd  media-server-demo-node

npm install

```

## 4. 运行

```
node index.js <ip>

```

## 5. Demo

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


##文章参考

1. [media-server-demo-node](https://github.com/medooze/media-server-demo-node)