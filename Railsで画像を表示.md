1. 画像バイナリーで返すメソッドを作る。    
send_dataはActionController::DataStreamingのメソッド。controllerはActionControllerを継承しているので、controllerに書くのが良さそう。    
例：
```rb
class StarMastersController < ApplicationController
  def show
    @StarMaster = StarMaster.find(params[:id])
    send_data @StarMaster.image, type: @StarMaster.pictype, disposition: "inline"
  end
end
```
2. routesを設定する       
例：
```rb
resources :star_masters, :only => [:show]
```

http://b0npu.hatenablog.com/entry/2016/05/08/113752

http://sha.ngri.la/index.php/Railsで画像をデータベースに登録し表示する%E3%80%82