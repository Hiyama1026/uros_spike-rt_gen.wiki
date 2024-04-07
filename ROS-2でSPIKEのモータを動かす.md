# 目標
- 本ツールの使用に慣れる
- ROS 2プログラムでSPIKEのモータを動かす
    - サンプル「[motor_sample](https://github.com/Hiyama1026/uros_spike-rt_gen/tree/master/sample/motor_sample)」を開発する

# モータチュートリアル
## 1. ロボットの構成を決定する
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


## 2. 設定ファイルを記述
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

## 3. 本ツールの実行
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

## 4. ROS 2アプリケーションの開発
ここからは，ユーザアプリケーションであるROS 2プログラムの開発に移ります．
<br>
ToDo

# Tips
- モータに負荷（ロボットの重さなど）がかかる場合はPWM値指定で駆動した方が良い
    - 負荷がかかる状態で速度指定によりモータを駆動すると，回転速度が安定しない事が確認されている
- 周期送信を行うトピックの送信QoSはbest-effortを使用した方がよい
    - reliableを使用するとACK処理が行われる
    - この処理が負荷となり，周期送信(100ms周期程度でも)の場合はデータをドロップすることが確認されている