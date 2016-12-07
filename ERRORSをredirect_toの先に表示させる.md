更新機能でエラーが発生した場合、URLが既にSHOWのURLに遷移されています、

SHOWが作っていないCONTROLLERの場合、そのままだとエラーになりますので、

このような場合では、エラーが発生した時、SHOWではなく、EDITとか更新前のページ

にredirectさせます、でもredirectさせた場合更新のエラー情報がなくなるので、

それなの情報をredirect先でも見えるために下記のような実装にしてください。

> 
      # エラー情報を遷移先に渡す
      session[:errors] = @guide.errors.full_messages
      # メッセージ送信ページに遷移
      redirect_to edit_guide_path @guide