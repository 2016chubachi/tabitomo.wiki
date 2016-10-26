* 画像用のモデルを作っておく      
例：
```rb
class StarMaster < ActiveRecord::Base
  has_many :user_reviews

  IMAGE_TYPES =
  { "image/jpeg" => "jpg", "image/gif" => "gif", "image/png" => "png" }

  #DBのpictypeを取得して、上のIMAGE_TYPESのハッシュを返す
  #現状のテーブルの値はimage/gif　なので　gif が返る
  def extension
    IMAGE_TYPES[pictype]
  end

end

```
* 画像バイナリーで返すメソッドを作る。    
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
* routesを設定する       
例：
```rb
resources :star_masters, :only => [:show]
```

以下のようなURLを叩くとshowメソッドが呼ばれて画像が表示される
http://localhost:3000/ja/star_masters/1

取得した画像をimage_tagで表示する    
例：
```rb
module ApplicationHelper
  def star_image_tag(star_master)
    path =  star_master_path(star_master, format: star_master.extension)
    image_tag path
  end
end
```
例ではApplicationで使えるようにApplication Helperに定義している。Application Helper に定義しなくても良い

* 参考

http://b0npu.hatenablog.com/entry/2016/05/08/113752

http://sha.ngri.la/index.php/Railsで画像をデータベースに登録し表示する%E3%80%82