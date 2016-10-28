

memberのモデル名が Member の場合は以下。

before_action :authenticate_member!

memberがサインインしているかどうかを検証するメソッド。

member_signed_in?

現在サインインしているmemberを取得。

current_member

memberのセッション情報にアクセス。

member_session

