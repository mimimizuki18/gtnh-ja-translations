機械の種類: {color_machine_type:BECハッチ}
{color_mode:一時停止制御}
ハッチがレッドストーン信号を受け取ると、{color_key:{item:gregtech:gt.blockmachines:15757}}を一時停止します
ノードは即座に一時停止するか、次の段階に入るときに一時停止するかを選べます
一時停止中のノードは凝縮体を消費せず、余計な凝縮体が混ざっていても失敗しませんが、電力は消費し続けます
新しいレシピを開始することもできますが、進行する前にすぐ待機状態になります
{hr}
{color_mode:並列制御}
{color_key:{item:gregtech:gt.blockmachines:15757}}がレシピを処理するときの最大並列処理数を制御します
{color_mechanic:仮数}は、受け取ったレッドストーン信号の強度で決まります
{color_mechanic:指数}は、設定したゴースト回路の番号で決まります
{color_parallel:並列処理数}{color_formula: = 仮数 × 16^指数}
{color_key:{item:gregtech:gt.blockmachines:15759}}は複数使うことができ、それぞれの{color_parallel:並列処理数}が合計されます
