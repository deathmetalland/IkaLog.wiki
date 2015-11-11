# Mac環境における IkaLog 開発環境の構築

IkaLog 開発（もしくは実効）に必要な Python 3.4 環境を MacOS X 上に開発するための手順です。

参考: [開発のヒホ MacでIkaLogを使ってみる](http://hiho-developer.hatenablog.com/entry/20151018/1445154035)

## Homebrew をインストールする

````bash
ruby -e "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/master/install)"
````

## Homebrew で Python3, OpenCV 3.x 及びその他依依存パッケージをインストール

````bash
brew install python3
brew install numpy --with-python3
brew link numpy
brew install opencv3 --with-python3 --with-ffmpeg
brew link opencv3 --force

pip3 install slackweb
pip3 install fluent-logger
pip3 install requests-oauthlib
pip3 install urllib3
pip3 install u-msgpack-python
pip3 install Pillow
pip3 install tornado
````

IkaUI のテストに必要なパッケージ
```` 
pip3 install --upgrade --trusted-host wxpython.org --pre -f http://wxpython.org/Phoenix/snapshot-builds/ wxPython_Phoenix
pip3 install PyYAML
````
## とりあえずのテスト

Python から各種モジュールがロードできることを確認

````
dhcp44-82:~ hasegaw$ python3
Python 3.4.3 (default, Jul 13 2015, 12:18:23)
[GCC 4.2.1 Compatible Apple LLVM 6.1.0 (clang-602.0.53)] on darwin
Type "help", "copyright", "credits" or "license" for more information.
>>> import cv2
>>> import numpy
>>> import wx
>>> (Ctrl-D入力し終了)
dhcp44-82:~ hasegaw$
```