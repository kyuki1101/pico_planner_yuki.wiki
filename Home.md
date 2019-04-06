### docker起動
```
docker-compose up -d
```

### 立ち上がっているコンテナに入る
```
docker-compose exec web bash
```

### 失敗したコミットを消す
```
git reset --hard HEAD^
```

## エリクサー・フェニックス

### 画像の例
```
<%= tag :img, src: Routes.static_path(@conn, "/images/home/fig_logo.png"),
        style: "width:100px;" %>
```
###
```
```

###
```
```