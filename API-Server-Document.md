# Github Login
リダイレクトなりでこのURL にアクセスするように仕向けるとログインさせれます。
https://github-auth.azurewebsites.net/github/login

# Github Login の Callback
https://github-auth.azurewebsites.net/github/callback?code={Github の AccessToken}
URL クエリと本体にAccessToken が入っています。
