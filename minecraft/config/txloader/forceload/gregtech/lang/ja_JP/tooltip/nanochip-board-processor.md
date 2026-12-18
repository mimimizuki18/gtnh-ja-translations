#include:gregtech:nanochip-module
基板の{yellow:CC}を{aqua:「浸漬液」}で洗浄して加工します
{hr}
毎秒、供給された{aqua:「浸漬液」}で内部タンクを満たそうとします
内部タンクの容量は{dark_aqua:{var:capacity}{L}}で、機械が動くには少なくとも半分満たされている必要があります
レシピを実行すると液体の不純度が徐々に上がり、液体の量が多いほど不純になるまで時間がかかります
GUIで排出しきい値を設定すると、液体を自動的に排出して処理に回せます。初期値は{aqua:{var:flush}%}です
ナノチップ・レッドストーン入力ハッチにレッドストーン信号を与えると、液体タンクを自動的に排出します
手動・自動の排出には出力ハッチが必要です
{hr}
不純度{aqua:(y%)}はモジュールの効率に影響します:
{aqua:0%-{var:low}%} - {green:時間補正 = {var:low_base}% + ({var:low_slope} * y%)}
{aqua:{var:low}%-{var:high}%} - 通常の動作
{aqua:{var:high}%-100%} - {dark_red:時間補正 = 100% + (2% * y%)}
{hr}
{light_purple:{italic:しっかり濡らさなきゃ}}
