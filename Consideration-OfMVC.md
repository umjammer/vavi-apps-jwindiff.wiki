# MVC 考察

## Controller

 * C は M を弄るものだから M とは密接な関係を持つ ... `Controller#setModelProperty()`
 * V を持ってもいけない
 * `FooController`

 たいていのプラットフォームの場合 View と Controller は同じコンポーネントで
 構成されているためその部分を抜き出したもの。i.e. `SwingController`

## Model

 * M は POJO でありたい
 * `ViewListener` を持ちたくない → AOP ？
 * 画面遷移、画面の見栄えのみのモデルもある(通常のモデルはセーブされるデータ)

## View

 * `ViewListener` は V に属するべき
 * C はもってたらあかんやろ
