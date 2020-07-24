どうやらhirb-unicodeを使用しているのが原因な様子。

hirb-unicodeは使用するunicode-display_widthが古いので、他のgemとの相性が悪いそうです。
代わりに「hirb-unicode-steakknife」を使用すると、unicode-display_widthのピンポイントでのupdate及びrubocop-railsのbundle installが出来る様になりました。
こういう事もあるのですね。。。

この環境でrubocopの動作周りの設定を整えていきます。

参考：[https://qiita.com/mexelout/items/adc50b6233770f6f4377](https://qiita.com/mexelout/items/adc50b6233770f6f4377) 