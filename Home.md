セットアップがらみでめんどくさかったのでまとめ

# rubyinstaller
## gem update
## gem install ffi
## gem install selenium-webdriver
## gem install webdrivers
# openjdk
# eclpse(java ide)
## pleadis(好み)
## マーケットプレイスからruby dltkをインストール
## 設定
#動作確認
<pre>
require 'selenium-webdriver'

Selenium::WebDriver::Chrome::Service.driver_path=${yourSeleniumDriverPath}

driver = Selenium::WebDriver.for :chrome
driver.get "http://www.google.co.jp"
driver.close
</pre>