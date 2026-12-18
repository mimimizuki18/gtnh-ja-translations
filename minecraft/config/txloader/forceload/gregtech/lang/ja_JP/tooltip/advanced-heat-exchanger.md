大型熱交換器32台分に相当します
入力は{color_hot:溶岩}、{color_hot:IC2高温冷却材}、{color_hot:蓄熱用溶融塩(加熱済み)}のいずれか
出力は{color_cold:パホイホイ溶岩}、{color_cold:IC2冷却材}、{color_cold:蓄熱用溶融塩(冷却済み)}のいずれか
その過程で蒸留水を{color_steam:蒸気}か{color_steam:過熱蒸気}に変換します
高温の液体の入力量が一定の{light_purple:しきい値}を超えると{color_steam:過熱蒸気}を出力します
蒸留水が尽きると即座に爆発します
{hr}
{color_hot:溶岩} | 過熱しきい値 {light_purple:{var:lava_threshold} {L}/s} | 最大入力 {color_hot:{var:lava_max_input} {L}/s} | 最大出力 {color_steam:{var:lava_max_output} {L}/t 過熱蒸気}
{color_hot:IC2高温冷却材} | 過熱しきい値 {light_purple:{var:coolant_threshold} {L}/s} | 最大入力 {color_hot:{var:coolant_max_input} {L}/s} | 最大出力 {color_steam:{var:coolant_max_output} {L}/t 過熱蒸気}
{color_hot:蓄熱用溶融塩(加熱済み)} | 過熱しきい値 {light_purple:{var:salt_threshold} {L}/s} | 最大入力 {color_hot:{var:salt_max_input} {L}/s} | 最大出力 {color_steam:{var:salt_max_output} {L}/t 過熱蒸気}
{hr}
本体に回路を入れると、蒸気と引き換えに過熱しきい値を下げられます
回路の設定値が{var:min_circuit}を超えるごとに、過熱しきい値{light_purple:-{var:threshold_reduction}%}、蒸気出力{color_loss:-{var:steam_penalty}%}
