
<template>
  <v-container>
    <h2>自主制作：AIを活用した写真ギャラリーサイト（HTML・CSS）</h2>

    <img
      alt="写真ギャラリーサイト"
      src="./img/work4.jpg"
      class="siteworkimg"
    />

    <div class="workdetailarea">
      <p>
        AIを活用したWebサイト開発を経験するために、
        <strong>ChatGPT・Claudeを利用して制作した写真ギャラリーサイト</strong>です。
      </p>

      <h3>サイト名</h3>
      <p>写真ギャラリーサイト</p>


      <h3>URL</h3>
      <p>
        <a href="https://ym20190511.com/portfolio/"
        target="_blank"
        rel="noopener noreferrer"
          >https://ym20190511.com/portfolio/</a
        >
      </p>
    </div>

    <h2>制作の過程</h2>

    <h3>担当範囲</h3>
    <ul>
      <li>コンセプト</li>
      <li>AIを活用したコード生成</li>
      <li>WordPressとの連携</li>
      <li>動作確認・修正</li>
    </ul>

    <h3>スキル</h3>
    <ul>
      <li>ChatGPT</li>
      <li>Claude</li>
      <li>HTML</li>
      <li>CSS</li>
      <li>WordPress</li>
    </ul>

    <h2>コンセプト</h2>
    <p>
      AIを活用したWebサイト開発を経験することを目的に制作した
      <strong>写真ギャラリーサイト</strong>です。
    </p>
    <p>
      WordPressで管理している画像をHTMLで構築したページに表示する仕組みを採用しています。
    </p>

    <h2>ポイント</h2>
    <p>
      AIによるコード生成とWordPressで管理している画像の活用を中心に制作しました。
    </p>

    <h3>AIを活用したHTML・CSSの生成</h3>
    <v-row class="workdetailarea">
        <p>
          <strong>ChatGPT・Claude</strong>を活用し、HTML・CSSのコードを生成しました。
        </p>
        <p>
          AIを利用してWebサイトのコードを作成する開発手法を経験しました。
        </p>
    </v-row>

    <h3>WordPressで管理している画像をHTMLに表示</h3>
    <v-row class="workdetailarea">
      <v-col cols="12" sm="6" md="6" lg="6" xl="6">
        <img src="./img/work4-detail.jpeg" alt="WordPressでの画像管理" />
      </v-col>
      <v-col cols="12" sm="6" md="6" lg="6" xl="6">
        <p>
          写真は<strong>WordPressのメディアライブラリで管理</strong>しています。
        </p>
        <p>
          WordPressで管理している画像をHTMLから参照し、写真ギャラリーに表示する構成にしました。
        </p>
        <p>
          画像の管理とWebページの表示を分けることで、既存のWordPress環境を活用したサイト制作を行いました。
        </p>
      </v-col>
    </v-row>

    <div class="text-center">
      <router-link to="/">
        <v-btn class="ma-2" x-large color="black">一覧へ</v-btn>
      </router-link>
    </div>
  </v-container>
</template>

<style scoped>
h3 {
  margin-bottom: 30px;
  font-size: 1.25rem;
  padding: 0.25em 0.5em;
  background: transparent;
  border-left: solid 5px #000;
}

p {
  margin-bottom: 20px;
}

.sitedesign {
  border: 1px solid rgb(192, 192, 192);
}
</style>
