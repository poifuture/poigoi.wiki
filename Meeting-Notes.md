https://japanknowledge.com/contents/kadokawakogo/hanrei06.html

# 06/20/2019

## Feature

* [Primary] Furigana vocabulary
* [Primary] Ebbinghaus curve
* [Primary] Quick learning dictionary 速记词典
* [Primary] Switching between Gakko Bunpo and Kyoiku Bunpo 支持学校文法和教育文法
* [Primary] Beginner mode 新手模式
* [Planning] Article segmentation adding words 通过文章添加想学单词
* [Planning] Speech recognize adding words 通过音视频识别想学单词
* [Planning] Quiz-oriented mode 应试模式
* [Planning] Beginner's vocabulary (chunibyo/bangumi)
* [Planning] Example sentences from bangumi
* [Donate] Kawaii audio (real people)
* [Donate] Proofreading

## Coding

* The easiest way to display Furigana is using html5 ruby tag
* WeChat Mini Program (WeChatMP)
  - The DOM of WeChatMP is quite different than html. It's not easy to let WeChatMP to render as same as other platforms.
  - The WebView will take the entire screen of WeChatMP
  - Taro framework can render react app with native WeChatMP components. However, due to above reason, the rendered UI is quite limited.
  - The offline mode in WeChatMP is unpredictable.
  - The storage of WeChatMP is limited to 10MB
* Native app
  - Again, there's no native way to display Furigana. So React Native is not an option.

Decision: Use Pure React Web to write the app. Use taro with WebView to build on different platforms.

# Reference

* Furigana API: https://developer.yahoo.co.jp/webapi/jlp/furigana/v1/furigana.html
* Text to speech: https://voicetext.jp/samplevoice/
* Speech to text: https://github.com/Uberi/speech_recognition
* https://ja.wikipedia.org/wiki/%E6%97%A5%E6%9C%AC%E8%AA%9E%E6%95%99%E8%82%B2
* https://ja.wikipedia.org/wiki/%E5%AD%A6%E6%A0%A1%E6%96%87%E6%B3%95
* http://ezproxy.lib.hit-u.ac.jp/rs/bitstream/10086/25453/1/jle0000100010.pdf
* https://en.wikipedia.org/wiki/Romanization_of_Japanese
* https://en.wikipedia.org/wiki/Hepburn_romanization

