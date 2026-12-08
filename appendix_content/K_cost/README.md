# Cost

The experiment consumed 18,079,919 input tokens and 2,197,385 output tokens. The LLM model used for the experiment costed $1.25 for a million input tokens and $10 for a million output tokens bringing the total cost to $44.55. Out of this cost, processing Node issues was the cheapest at $8.14 followed by Deno ($17.18) and Bun ($19.23). A detailed breakdown of token consumption and cost can be found in Table 1.

|                  | Filter Input | Filter Output | PoC Generation Input | PoC Generation Output | Verifier Input | Verifier Output | Translator Input | Translator Output | Cross Runtime Verifier Input | Cross Runtime Verifier Output |       Cost |
| ---------------- | -----------: | ------------: | -------------------: | --------------------: | -------------: | --------------: | ---------------: | ----------------: | ---------------------------: | ----------------------------: | ---------: |
| **Node**         |       823205 |         10500 |               932705 |                278177 |        1254602 |            7738 |                0 |                 0 |                      1093224 |                          5332 |      $8.14 |
| **Deno**         |      1506847 |         27731 |              1568043 |                538969 |        1981093 |           12830 |           497129 |            210069 |                      1824550 |                          7143 |     $17.18 |
| **Bun**          |      1822288 |         20280 |              1389223 |                652779 |        1307527 |           12584 |           664511 |            404161 |                      1414972 |                          9092 |     $19.23 |
| **Total tokens** |      4152340 |         58511 |              3889971 |               1469925 |        4543222 |           33152 |          1161640 |            614230 |                      4332746 |                         21567 |            |
| **Cost**         |        $5.19 |        $0.585 |                $4.86 |                $14.69 |          $5.67 |           $0.33 |            $1.45 |             $6.14 |                        $5.41 |                         $0.21 | **$44.55** |

_Table 1: Detailed token consumption and cost breakdown of Cross runtime Study_
