# 分析
chartingしたものを除いて点数を分析
while_doingしているものほど集中度が低く，得点も低いことを望む


# アンケートの内容
charting: カンニング
0: カンニングをした
1: カンニングをしてない

nonsense: デタラメ（ランダム，運任せ）
0: デタラメ
1: デタラメじゃない

while_doing: (ゲーム，動画視聴等）しながら
0: ゲームしながら
1: ゲームしてない


# 送受信するjsondata


```
uri: "/save_concent"
{
    type: "用いたe-learningの手法",
    id: "画像保存先のID",
    measurement: "集中度の測定方法",
    concentration_data: [{集中度のリスト}...],
　　
}

uri: "/get_id"
{
    type: "用いたe-learningの手法",
}
```