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



