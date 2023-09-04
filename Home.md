Welcome to the miniEC wiki!

# トラブルシューティング

## slave 側(USB でつないでない方)でキー入力できない



### TRRS ケーブルの差し込みが不十分

TRRS ジャックが固くケーブルが奥まで刺さっていないことがあります。下図を参考に奥まで刺さっていなかった場合は奥まで差し込んでください。固い場合は無理に刺さずケーブルを回しながらなどしてゆっくりと差し込んでください。


差し込みが不十分な例

![trrs_jack_miss](https://github.com/goropikari/miniEC/assets/21122112/1306d0ac-788c-4d36-9f98-5737ecf2ff4f)


差し込みが正しくなされている例

![trrs_jack_ok](https://github.com/goropikari/miniEC/assets/21122112/eb37d026-307c-4235-833f-cacf9ddedddc)



### ProMicro のハンダ不良

ProMicro にハンダ不良があると通信ができないことがあります。特にデータ通信で使う `D1` pin, 左右判定に使う `D2` pin 周辺のはんだ付けをし直してみてください。

![promicro](https://github.com/goropikari/miniEC/assets/21122112/1fb9be2e-6981-4879-a79f-271f7ae3612a)



### 基板の導通確認

下図の線を引いたところの端点にテスターを当て導通確認を行ってください

![left_rev](https://github.com/goropikari/miniEC/assets/21122112/6a05acb9-255d-4304-9e93-e4f0b5919b7e)

![right_rev](https://github.com/goropikari/miniEC/assets/21122112/55c34247-7fd6-47f3-ae5d-37c724e71cae)


### その他

- 左右の ProMicro にそれぞれファームウェアを書き込む
  - 片方だけでは動きません
- TRRS ケーブルを他のものでも試す
- USB ケーブルを他のものでも試す
- USB ケーブルをハブでなく PC 本体に直接差す
- 別の ProMicro で試してみる
  - 当方では 3.3 V 版の ProMicro では動作確認を行っておりません
- TRRS ケーブルで左右の基板をつなぎ、slave 側の TRRS ジャックの電圧を測定する
  - master 側の電気が slave 側に流れているかの確認
  - VCC が 3 V 代の場合 3.3 V の ProMicro を使用されているかもしれません。その場合は 5 V 版の ProMicro で試してみてください