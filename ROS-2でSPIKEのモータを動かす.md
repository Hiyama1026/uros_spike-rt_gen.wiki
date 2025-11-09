# 目標
- 本ツールの使用に慣れる
- ROS 2プログラムでSPIKEのモータを動かす
    - サンプル「[motor_sample](https://github.com/Hiyama1026/uros_spike-rt_gen/tree/master/sample/motor_sample)」を開発する

# モータチュートリアル
## 1 ロボットの構成を決定する
まず，作成するロボットの構成を決定します．今回のチュートリアルはROS 2でモータを動かす事が目的であるため，Hubとモータのみを使用したロボットを作成することとします．
<br>
モータをHubの**ポートA**と**ポートD**，及び**ポートE**に接続してください．
<br>
<br>
また，SPIKEではポートに接続するデバイスの機能以外にも，下に示すようなHubに内蔵されているモジュールの機能を利用する事ができます(本ツールでサポートする機能のみを表示)．
- IMU(ジャイロセンサまたは温度センサ)
- バッテリー情報の取得
- 本体ボタン
- スピーカ
<br>
本ツールではこれらのHub内蔵モジュールの機能の取捨選択が可能となっています．そのため，不要な機能は削除することを推奨します．
今回のチュートリアルで作成するロボットは，Hub内蔵モジュールの機能を全て使用しないものとします．
<br>
また，使用する各モータに対する設定は以下の通りとします．
<br>

- ROS 2(ユーザアプリケーション)からmicro-ROS(SPIKE)にパブリッシュする，モータの回転速度指令値の送信QoSは全てbest-effortとする
- 各モータの回転の正方向は以下の通りとする
    - ポートAのモータ：時計まわり
    - ポートDのモータ：反時計まわり
    - ポートEのモータ：時計まわり
- 各モータの駆動方法は以下の通りとする
    - ポートAのモータ：PWM値指定
    - ポートDのモータ：速度指定
    - ポートEのモータ：速度指定

<br>

加えて，今回のチュートリアルではモータを使用するため，生成されるmicro-ROSプログラムはROS 2プログラムに向けて，周期的にモータのエンコーダ値等のセンサ値をパブリッシュします．この周期は10msとします(後述の設定ファイル記述例では```hub_program_cycle: 10```が該当箇所です)．


## 2 設定ファイルを記述
上で述べたロボットの構成を設定ファイルに記述します．まず設定ファイルのテンプレートを作成するため，以下のコマンドを実行してください．
- ```$ cd ~/asp_uros_ws/micro-ROS_ASP3/uros_spike-rt_gen    # 本ツールのトップへ移動```
- ```$ python3 generate_uros.py -setup```
<br>
ポートに接続するデバイスを聞かれるため，PortAとD，及びEにmotorと入力してください．何も接続しないポートにはnoneを入力するか，何も入力せずにEnterを押してください．
<br>
すると，デバイスの接続ポートを反映した設定ファイル「uros_config.yml」が生成されます．このファイルに下記のように設定内容を追加してください．
<br>
<br>

    PortA:
      device: motor
      qos: best-effort
      wise: clock
      run_mode: set-power

    PortD:
      device: motor
      qos: best-effort
      wise: counter-clock
      run_mode: set-speed

    PortE:
      device: motor
      qos: best-effort
      wise: clock
      run_mode: set-speed

    hub:
      hub_program_cycle: 10
      enable_imu: False
      enable_battery_management: False
      enable_button: False
      enable_speaker: False
      opening: True

## 3 本ツールの実行
本ツールを実行して各種ファイルを生成します．今回はmicro-ROSファームウェアのビルドとmicro-ROSアプリプログラムのビルド・SPIKEへの書き込みを自動化するオプションを使用します．自動化オプション使用時に実行されるコマンドは```$ python3 generate_uros.py -h```で確認してください．
<br>
SPIKEをDFUモードにして本ツールを実行しているLinux PCに接続し，本ツールのトップで下記コマンドを実行してツールを実行してください．
- ```$ python3 generate_uros.py -n motor_sample -lu```
<br>

上記コマンドの```lu```オプションはビルド等の自動化オプションです．また，```-n```オプションは生成パッケージに任意の名前をつけるオプションであり，今回はmotor_sampleと名付けています．
<br>

コマンド実行後，```uros_spike-rt_gen/gen```にmotor_sampleというディレクトリが生成され，この中にmicro-ROSパッケージとカスタムメッセージ型のメッセージ定義パッケージが生成されています．micro-ROSパッケージは```-n```で指定した名前で生成され，メッセージ型定義パッケージは指定した名前に_msgを追加した名前で生成されます．

- mototr_sample：micro-ROSパッケージ
- motor_sample_msg：メッセージ型定義パッケージ

本来はこれらのパッケージを手動でビルド，書き込みを行う必要がある(参考：[SPECIFICATION.md](https://github.com/Hiyama1026/uros_spike-rt_gen/blob/master/SPECIFICATION.md))が今回は```-lu```オプションを使用しているため，これらは必要ありません．

## 4 ROS 2アプリケーションの開発
ここからは，ユーザアプリケーションであるROS 2プログラムの開発に移ります．これまでに作成したmicro-ROSプログラムの通信相手となるプログラムです．
<br>
このチュートリアルではサンプルとして用意している[motor_run_sumple](https://github.com/Hiyama1026/uros_spike-rt_gen/tree/master/sample/motor_sample/motor_run_sample)を作成します．
<br>

### 4.1 パッケージの準備
まず，先ほど生成したメッセージ型定義パッケージ(```motor_sample_msg```)を環境構築で作成したROS 2のワークスペースにコピーします．```motor_sample_msg```を```~/asp_uros_ws/ros2_ws/src```にコピーしてください．
<br>
<br>
続いて，アプリケーション用のROS 2のパッケージを作成します．ROS 2ワークスペースの```src```ディレクトリでROS 2のPythonパッケージを作成してください．作成は通常のROS 2パッケージの作成方法により作成してください．サンプルプログラム「[motor_run_ple](https://github.com/Hiyama1026/uros_spike-rt_gen/tree/master/sample/motor_sample/motor_run_sample)」に仕様を揃える為，ノード名等は下記の通り作成することを推奨します．
- パッケージ名：motor_run_sample
- ノード名：motor_run_node
- アプリケーションファイル名：motor_run_node.py

### 4.2 アプリケーション開発
### 4.2.1 メッセージ型のインポート
まず，必要なメッセージ型のインポートを行います．モータを使用する上で必要となるトピックはSPECIFICATION.mdの「[ROS2→uROS（ユーザがパブリッシュ）のトピック](https://github.com/Hiyama1026/uros_spike-rt_gen/blob/master/SPECIFICATION.md#:~:text=ROS2%E2%86%92uROS%EF%BC%88%E3%83%A6%E3%83%BC%E3%82%B6%E3%81%8C%E3%83%91%E3%83%96%E3%83%AA%E3%83%83%E3%82%B7%E3%83%A5%EF%BC%89%E3%81%AE%E3%83%88%E3%83%94%E3%83%83%E3%82%AF)」のモータの欄に示す通りであり，これらのトピックで使用するメッセージ型のインポートを行います．
<br>
アプリケーションファイルに以下のように記述してください．

```
import rclpy        # ROS 2向けPythonパッケージ

from std_msgs.msg import Int16
from motor_sample_msg.msg import MotorStopReset
```

MotorStopResetはROS 2アプリからSPIKE上のmicro-ROSプログラムに向けてパブリッシュをするトピックのメッセージ型であり，エンコーダ値のリセット指令情報とモータのストップ指令情報を保持します．
- MotorStopReset.msgの中身
    ```
    bool motor_reset
    int8 motor_stop_hold
    ```

反対にmicro-ROSからROS 2に向けてパブリッシュするトピックのメッセージ型をインポートします．本ツールでは，**Hubの本体ボタンの押下情報とHubのバッテリー情報以外のデータは全てspike_statusという名前のトピックに格納されます**（参考：SPECIFICATION.mdの「[uROS→ROS2(ユーザがサブスクライブ)のトピック](https://github.com/Hiyama1026/uros_spike-rt_gen/blob/master/SPECIFICATION.md#urosros2%E3%83%A6%E3%83%BC%E3%82%B6%E3%81%8C%E3%82%B5%E3%83%96%E3%82%B9%E3%82%AF%E3%83%A9%E3%82%A4%E3%83%96%E3%81%AE%E3%83%88%E3%83%94%E3%83%83%E3%82%AF:~:text=uROS%E2%86%92ROS2(%E3%83%A6%E3%83%BC%E3%82%B6%E3%81%8C%E3%82%B5%E3%83%96%E3%82%B9%E3%82%AF%E3%83%A9%E3%82%A4%E3%83%96)%E3%81%AE%E3%83%88%E3%83%94%E3%83%83%E3%82%AF)」）．今回はボタンもバッテリー情報も使用しないため，spike_statusで使用するメッセージ型のみインポートします．前述のインポートの記述の下に下記を追加してください．

```
<省略>
from motor_sample_msg.msg import SpikePrimeMessage
```

SpikePrimeMessageは各種デバイスのセンサ値等を格納するため，デバイスの接続状況に応じて内容が変化します．今回は各モータのエンコーダ値を格納しています．

- SpikePrimeMessage.msgの中身
    ```
    int32 motor_a_count
    int32 motor_d_count
    int32 motor_e_count
    ```

変数名の小文字のアルファベットは，対象とするモータの接続ポートを示しています．

### 4.2.2 パブリッシャ・サブスクライバの初期化

SPECIFICATION.mdに示す通り，ROS 2からmicro-ROSへは2つのトピックを使用して指令を出します．
- モータの回転速度を指定するためのトピック
- モータのエンコーダ値をリセット，及びモータにブレーキをかけるためのトピック

そして，今回はモータを3個使用し，それぞれがポートA，ポートD，ポートEに接続されているため，以下の6個のトピックを使用することになります．
- 使用するトピックのトピック名
    - motorA_speed
    - motorA_stop_reset
    - motorD_speed
    - motorD_stop_reset
    - motorE_speed
    - motorE_stop_reset

これらのトピックの送信QoSはこれまでに述べた通り，**全てbest-effort**です．上記6個のトピックのパブリッシャと，ROS 2アプリケーションがサブスクライブするトピックであるspike_statusのサブスクライバの初期化を行います．
<br>
まず，ROS 2ノードの生成とQoSのカスタマイズに必要なライブラリをインポートします．これまでに記述したインポート部分の下に，下記のように追加してください．
```
import rclpy
from std_msgs.msg import Int16
from motor_sample_msg.msg import MotorStopReset
from motor_sample_msg.msg import SpikePrimeMessage

from rclpy.node import Node          # ノード
from rclpy.qos import QoSProfile     # カスタムQoS
```

これでインポートは完了です．ここからはノードの生成とパブリッシャ・サブスクライバの初期化を行います．
<br>
記述方法はROS 2の標準的な記述方法と変わりません．これまでに述べたトピック名と変数名を反映させます．下記のようにノードの初期化処理を記述してください．ただし，今回のチュートリアルではパブリッシャとサブスクライバを同一ノード内で初期化します．また，サブスクライバコールバック関数の名前は```dev_status_on_subscribe```としています．変数```motor[PORT]_count```の初期化も行っていますが，これは後にサブスクライバコールバック関数で使用します．

```
<前略>
from rclpy.qos import QoSProfile

class MyPublisherNode(Node):
    # 初期化
    def __init__(self):     # コンストラクタ
        super().__init__("motor_run_node")

        qos_profile = QoSProfile(depth=10, reliability=2)    # reliability=2 でbest-effortに

        # 変数
        self.motorA_count = 0
        self.motorD_count = 0
        self.motorE_count = 0

        # パブリッシャーの生成
        self.motorA_stop_reset_publisher = self.create_publisher(MotorStopReset, "motorA_stop_reset", qos_profile)
        self.motorA_speed_publisher = self.create_publisher(Int16, "motorA_speed", qos_profile)
        self.motorD_stop_reset_publisher = self.create_publisher(MotorStopReset, "motorD_stop_reset", qos_profile)
        self.motorD_speed_publisher = self.create_publisher(Int16, "motorD_speed", qos_profile)
        self.motorE_stop_reset_publisher = self.create_publisher(MotorStopReset, "motorE_stop_reset", qos_profile)
        self.motorE_speed_publisher = self.create_publisher(Int16, "motorE_speed", qos_profile)

        # サブスクライバーの生成
        self.dev_status_subscription = self.create_subscription(
            SpikePrimeMessage, "spike_status", self.dev_status_on_subscribe, qos_profile)
```

周期処理を行うために，ROS 2のタイマを追加します．タイマの名前は```timer_on_tick```とし，呼び出し周期は10msとします．上記のサブスクライバの初期化の下に以下を加筆してください．
```
        <前略>
        # サブスクライバーの生成
        self.dev_status_subscription = self.create_subscription(
            SpikePrimeMessage, "spike_status", self.dev_status_on_subscribe, qos_profile)

        # タイマーの生成 
        self.timer_callback = self.create_timer(0.01, self.timer_on_tick)
```

最後にサブスクライバコールバック関数を記述します．サブスクライバコールバック関数ではサブスクライブしたトピックが格納しているメッセージをアプリケーション側で保存する必要があります．下記のように作成してください．

```
<前略>
class MyPublisherNode(Node):
    # 初期化
    def __init__(self):     # コンストラクタ
        super().__init__("motor_run_node")

        qos_profile = QoSProfile(depth=10, reliability=2)    # reliability=2 でbest-effortに

        # 変数
        self.motorA_count = 0
        self.motorD_count = 0
        self.motorE_count = 0
        <省略>

    # サブスクライバコールバック
    def dev_status_on_subscribe(self, devise_status):
        self.motorA_count = devise_status.motor_a_count
        self.motorD_count = devise_status.motor_d_count
        self.motorE_count = devise_status.motor_e_count      
```

### 4.2.3 メイン関数の作成
メイン関数でノードの生成等を行います．記述方法はROS 2の標準的な方法と同じです．以下のように作成してください．
```
# メイン
def main(args=None):
    # RCLの初期化
    rclpy.init(args=args)

    # ノードの生成
    node = MyPublisherNode()

    # ノード終了まで待機
    rclpy.spin(node)

    # ノードの破棄
    node.destroy_node()

    # RCLのシャットダウン
    rclpy.shutdown()


if __name__ == "__main__":
    main()
```

### 4.2.4 制御記述の作成
ここまでで，トピック，及びメッセージ型を扱う準備が整いました．残りは，micro-ROSからのエンコーダ値をサブスクライブし，それを元にモータへの指令値を計算し，それをパブリッシュしてモータを動かすような記述を行うのみです．この記述については，サンプルプログラムとして用意している[motor_run_node.py](https://github.com/Hiyama1026/uros_spike-rt_gen/blob/master/sample/motor_sample/motor_run_sample/motor_run_sample/motor_run_node.py)を参考にしてください (これまでのチュートリアルはこのプログラムに準拠しています)．
<br>

このサンプルの概要を以下に示します．
- 一度に回転するモータは一つだけ
- モータは360回転すると停止し，次のモータが回転を始める
- タイマを使用して，10ms周期でエンコーダ値の確認を行う
- 360度回転し終わったモータは，エンコーダ値をリセットし，ブレーキをかける



# Tips
- ログの出力
    - ROS 2ではログ出力に```print()```と```self.get_logger().info("文字列")```が使用できる
- モータに負荷（ロボットの重さなど）がかかる場合はPWM値指定で駆動した方が良い
    - 負荷がかかる状態で速度指定によりモータを駆動すると，回転速度が安定しない事が確認されている
- 周期送信を行うトピックの送信QoSはbest-effortを使用した方がよい
    - reliableを使用するとACK処理が行われる
    - この処理が負荷となり，周期送信(100ms周期程度でも)の場合はデータをドロップすることが確認されている