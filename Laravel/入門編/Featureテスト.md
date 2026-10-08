# Featureテスト

## Featureテストとは

Featureテストは、HTTPリクエストを入口として、ルート、Controller、Model、Viewなどを組み合わせた動作を確認するテストである。

例えば「ログイン中のユーザーが自分の投稿一覧を開くと、本人の投稿だけが表示される」という一連の振る舞いを確認できる。

Unitテストとの大まかな違いは次のとおり。

| 種類 | 主な対象 | 例 |
|---|---|---|
| Unitテスト | 単独のクラスやメソッド | 公開状態を判定するメソッド |
| Featureテスト | 複数の機能を通した振る舞い | 投稿一覧へアクセスして表示内容を確認 |

## Arrange、Act、Assert

テストは、次の3段階に分けて読むと理解しやすい。

```php
public function test_user_can_view_own_posts(): void
{
    // Arrange：テストに必要な状態を準備する
    $user = User::factory()->create();
    $post = Post::factory()->for($user)->create([
        'title' => '自分の投稿',
    ]);

    // Act：確認したい操作を実行する
    $response = $this
        ->actingAs($user)
        ->get(route('posts.index'));

    // Assert：期待した結果になったか確認する
    $response
        ->assertOk()
        ->assertSee($post->title);
}
```

- Arrange：ユーザーや投稿などの前提条件を作る
- Act：画面アクセスやフォーム送信を行う
- Assert：レスポンスやDBの状態を検証する

## Featureテストの基本形

```php
namespace Tests\Feature;

use App\Models\Post;
use App\Models\User;
use Illuminate\Foundation\Testing\RefreshDatabase;
use Tests\TestCase;

class PostIndexTest extends TestCase
{
    use RefreshDatabase;

    public function test_guest_is_redirected_to_login(): void
    {
        $response = $this->get(route('posts.index'));

        $response->assertRedirect(route('login'));
    }
}
```

`RefreshDatabase`を使うと、各テストを互いに影響しないDB状態で実行しやすくなる。

## よく使うテストメソッド

| メソッド | 役割 |
|---|---|
| `actingAs($user)` | 指定したユーザーでログインした状態にする |
| `get($url)` | GETリクエストを送る |
| `post($url, $data)` | POSTリクエストを送る |
| `assertOk()` | HTTPステータスが200であることを確認する |
| `assertRedirect($url)` | 指定先へリダイレクトされたことを確認する |
| `assertForbidden()` | HTTPステータスが403であることを確認する |
| `assertNotFound()` | HTTPステータスが404であることを確認する |
| `assertSee($value)` | レスポンスに文字列が含まれることを確認する |
| `assertDontSee($value)` | レスポンスに文字列が含まれないことを確認する |
| `assertViewHas($key)` | Viewへ指定したデータが渡されたことを確認する |
| `assertDatabaseHas($table, $data)` | DBに指定したレコードが存在することを確認する |

## 所有者の境界を確認する

本人のデータが表示されることだけでは、他人のデータが混ざらないことは保証できない。両方を同じテストで確認する。

```php
public function test_user_sees_only_own_posts(): void
{
    $user = User::factory()->create();
    $otherUser = User::factory()->create();

    $ownPost = Post::factory()->for($user)->create([
        'title' => '本人の投稿',
    ]);

    $otherPost = Post::factory()->for($otherUser)->create([
        'title' => '他人の投稿',
    ]);

    $response = $this
        ->actingAs($user)
        ->get(route('posts.index'));

    $response
        ->assertOk()
        ->assertSee($ownPost->title)
        ->assertDontSee($otherPost->title);
}
```

認証と所有者の境界は、正常系とは別に明示的なテストを用意する。

## 空状態を確認する

一覧が0件の場合も、画面が正常に表示され、利用者が次に何をすればよいか分かることを確認する。

```php
public function test_empty_message_is_displayed_when_user_has_no_posts(): void
{
    $user = User::factory()->create();

    $response = $this
        ->actingAs($user)
        ->get(route('posts.index'));

    $response
        ->assertOk()
        ->assertSee('投稿はありません');
}
```

## 表示内容を確認する観点

一覧画面では、要件に応じて次の内容を確認する。

- 投稿タイトルや作成日時が表示される
- 詳細画面へのリンクが正しい
- 公開中、下書き、非公開などの状態が正しく表示される
- 関連するコメント数などの集計値が表示される
- PC用とモバイル用の両方のナビゲーションに必要なリンクがある

リンクは文字列だけでなく、生成されたURLも確認する。

```php
$response
    ->assertSee($post->title)
    ->assertSee(route('posts.show', $post));
```

## 集計条件を確認する

`withCount()`へ条件を付けた場合は、集計対象と対象外の両方を用意する。

```php
Comment::factory()->for($post)->create([
    'is_approved' => true,
]);

Comment::factory()->for($post)->create([
    'is_approved' => false,
]);

$response = $this
    ->actingAs($user)
    ->get(route('posts.index'));

$response
    ->assertOk()
    ->assertSee('承認済みコメント: 1件');
```

対象データだけを作るテストでは、条件が誤って無視されていても成功する可能性がある。対象外データも一緒に作ることで、絞り込み条件まで検証できる。

## テスト観点のチェックリスト

1. 未認証ユーザーのアクセスは適切に制御されているか。
2. 本人のデータが表示され、他人のデータは表示されないか。
3. 0件の場合にも画面が正常に表示されるか。
4. 状態ごとの表示や優先順位は正しいか。
5. リンク先やルートパラメータは正しいか。
6. 条件付き集計は、対象外データを除外できているか。
7. レスポンスだけでなく、必要に応じてDBの変更も確認しているか。

#### 公式ドキュメント

- [Laravel 13.x HTTP Tests](https://laravel.com/framework/docs/13.x/http-tests)
- [Laravel 13.x Database Testing](https://laravel.com/framework/docs/13.x/database-testing)
- [PHPUnit 12 Documentation](https://docs.phpunit.de/en/12.0/)
