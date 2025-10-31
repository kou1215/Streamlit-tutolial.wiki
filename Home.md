## Streamlitチュートリアル説明資料
### ・テキスト表示コンポーネント

1. st.title("Streamlit tutolial")  
タイトルに使われる
2. st.header("Streamlit header")  
中見出しに使われる
3. st.text("Streamlit text")  
テキストを表示


### ・データ表示コンポーネント
1. st.table("Streamlit tutolial")  
静的なテーブルを表示
2. st.dataframe("dataframe")  
動的テーブルを表示する
3. st.metric("dataframe")  
指標を表示する

### ・入力ウィジェット（インタラクティブコンポーネント）
1. st.text_input("この中に入力")  
文字列を入力できるテキストボックスの表示
2. st.slider("年齢選択")  
スライダーを用いた数値の選択ができる
3. st.selectbox("プルダウン選択")  
プルダウンから一つ選択できる

### ・レイアウトコンポーネント
1. st.columns(columns)  
複数のカラムに分けて配置
2. st.tabs(["タブ","タブ"])  
タブ切り替えができる
3. st.sidebar  
サイドバーを作り、メニュー配置ができる


### ・ステータス表示コンポーネント
1. st.progress(0)  
処理の状況を表示する
2. st.spinner("処理中...")  
処理中にスピナーを表示
3. st.info("情報メッセージ")  
ユーザーに注意を表示する
