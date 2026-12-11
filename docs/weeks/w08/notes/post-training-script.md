# W08 Post-training 발표 대본

## @overview
제 파트는 MiMo와 MiMo-V2-Flash의 Post-training입니다. 범위가 두 논문에 걸쳐 있어서, 오늘은 질문 하나로 둘을 잇겠습니다. 여러 도메인 능력을 한 모델에 모을 때 하나를 올리면 다른 게 떨어지는 문제, 이걸 어떻게 피하느냐입니다. MiMo가 이 문제를 겪었고, Flash가 구조를 바꿔 답을 냈습니다. SFT 설정과 평가는 끝에 짧게 보겠습니다.

## @mimo-sft-rl
먼저 MiMo입니다. MiMo는 두 갈래로 실험했습니다. base에서 바로 RL한 RL-Zero, SFT를 먼저 하고 RL한 모델입니다. 표를 보면 RL-Zero도 base 대비 크게 오르지만, 최종 점수는 모든 행에서 SFT 후 RL이 가장 높습니다. 저자 말로는 바로 RL하면 상승폭은 크고, SFT를 거치면 천장이 높다. 형식만 맞추는 가벼운 SFT는 오히려 RL-Zero에 추월당했고, SFT 데이터를 6M까지 늘려도 RL 잠재력은 줄지 않았습니다. 즉 SFT는 두껍게 하는 게 맞았다는 결론입니다.

## @mimo-interfere
§3.6 Discussion에는 만들면서 얻은 교훈이 다섯 개 있습니다. 오늘 질문은 두 번째 줄에서 나옵니다. RL-Zero 후반, 2000에서 2500 step 사이에 코드 점수는 계속 오르는데 수학 점수는 흔들리면서 떨어졌습니다. 한 RL 안에 두 도메인을 섞었더니 서로 다툰 겁니다. 저자는 원인을 수학 보상의 hacking으로 봤습니다. 코드는 test case로 검증하니 속이기 어렵지만 수학은 답 형식을 파고들 수 있다는 거죠. 처방은 더 좋은 수학 문제 세트, 즉 데이터 품질이었습니다. 학습 구조 자체를 바꾼 건 Flash입니다.

## @seesaw
이게 MiMo만의 문제는 아닙니다. Flash는 이걸 see-saw effect라고 부르며 후학습의 첫 번째 문제로 꼽습니다. 우리가 W04에서 본 Qwen3도 같은 표를 냈습니다. 32B 모델이 Reasoning RL 뒤에 일반 과제 학습을 더 했더니, tool use와 지시 따르기는 크게 오른 대신 AIME와 LiveCodeBench는 2점 넘게 떨어졌습니다. Qwen3 저자는 범용성을 위해 이 trade-off를 받아들였다고 썼습니다.

## @four-ways
그럼 다른 팀들은 여러 능력을 어떻게 합칠까요. 크게 네 가지로 나눠 봤습니다. 첫째, Qwen3처럼 단계를 이어서 학습하는 방식. 앞 장처럼 뒤 단계가 앞 능력을 깎습니다. 둘째, W06 DeepSeek-V3와 GLM-4.5처럼 도메인 expert가 만든 데이터로 SFT하는 오프라인 증류. 셋째, Cohere Command A처럼 expert 모델들의 가중치를 평균내는 merge. 넷째가 on-policy 증류입니다. Qwen3도 작은 모델에 teacher 하나로 썼고, Flash는 이걸 teacher 여러 개로 넓혔습니다. Flash 저자는 앞의 세 방식을 콕 집어 비판합니다. 순차 학습과 merge는 능력끼리 trade-off가 생기고, 오프라인 데이터는 student가 자기 실수 상황을 못 배운다는 겁니다.

## @mopd-stages
Flash의 답, MOPD입니다. 세 단계예요. 먼저 SFT로 기본기를 만들고, 두 번째로 도메인마다 따로 RL을 해서 teacher를 여러 개 만듭니다. 이건 Alignment 파트 범위입니다. 세 번째가 핵심인데, student가 직접 답을 쓰고, 그 질문 도메인의 teacher가 토큰마다 채점합니다. 데이터를 합치는 것도, 가중치를 합치는 것도 아니라 teacher들의 판단을 합치는 겁니다. teacher는 RL 모델이든 SFT 모델이든 student 자신이든 될 수 있다고 합니다.

## @token-score
토큰마다 채점한다는 게 무슨 뜻인지 예시로 보겠습니다. 1부터 99까지 홀수의 합을 student가 두 번 풀었다고 하죠. 위쪽은 맞게 풀었고, 아래쪽은 1 더하기 99에 50을 곱해서 5,000이라고 틀렸습니다. 기존 RL의 ORM은 응답 끝에 맞음 1, 틀림 0만 줍니다. 어디서 틀렸는지는 모르죠. MOPD는 토큰마다 teacher가 이 토큰을 student보다 그럴듯하게 보는지를 점수로 줍니다. 그래서 곱하기 50에서부터 음수가 찍힙니다. 숫자는 설명용으로 지어낸 값입니다.

## @eq5
이제 수식입니다. 출발은 식 5, Reverse KL입니다. student가 뽑은 토큰마다 teacher 확률 나누기 student 확률의 log를 보고, 이걸 키우는 게 목표입니다. 앞 장의 토큰 점수가 바로 이 log 비율이에요. reverse라는 이름은 student가 쓴 답 위에서 잰다는 뜻입니다. 보통 증류는 teacher가 쓴 답을 따라 쓰는데, 그러면 student가 실제로 가는 길, 특히 자기가 실수한 상황은 못 배웁니다. 그래서 on-policy입니다.

## @eq67
그런데 식 5에는 뽑기가 들어 있어서 그대로 역전파할 수 없습니다. 미분해 보면 식 6이 나오는데, 토큰 점수 곱하기 log 확률의 gradient, 정확히 policy gradient 모양입니다. 표로 GRPO와 비교하면 loss 꼴은 같고 advantage 자리만 다릅니다. GRPO는 응답 단위 정답 점수, MOPD는 토큰 단위 teacher 점수. 그래서 증류를 RL 학습 코드로 그대로 돌릴 수 있습니다. 유도 과정은 부록에 넣었습니다.

## @eq89
실제 학습에는 손질이 두 개 더 붙습니다. 식 8의 w_t는 보정입니다. 답은 빠른 추론 엔진이 쓰고 학습은 학습 엔진이 하는데, 둘의 확률이 조금씩 달라서 그 비로 보정하고, 차이가 너무 큰 토큰은 버립니다. 식 9는 보상 합치기입니다. 기본 설정은 teacher 토큰 점수에 정답 여부 같은 ORM 보상도 더합니다. 촘촘한 신호와 최종 결과 신호를 같이 쓰는 거죠. α 값은 논문에 없습니다.

## @table7
결과입니다. 수학, 코드, agent처럼 RL teacher가 있는 도메인은 student가 teacher를 따라잡거나 넘었습니다. AIME 2025는 teacher 93.9, student 94.1입니다. 저자는 모든 도메인에서 최고 teacher 성능을 유지한다고 씁니다. 그런데 표를 끝까지 보면 창작 글쓰기는 3.9, BrowseComp는 6.3 떨어집니다. 둘 다 RL teacher가 아니라 student 자신이나 SFT 모델이 teacher인 도메인입니다. see-saw가 완전히 사라진 건 아니라는 게 표 안에 있습니다.

## @compare
네 방식을 다시 놓으면, MOPD의 차이는 두 가지입니다. student가 자기 답으로 배우고, 신호가 토큰 단위라는 것. 다만 이건 같은 조건 비교가 아닙니다. 각 논문이 자기 방식만 보고했으니 숫자끼리 겨루면 안 됩니다.

## @flash-sft
나머지 담당 범위는 짧게 보겠습니다. Flash SFT에서 저자는 num-zeros, gradient가 0인 파라미터 수를 안정 지표로 씁니다. MoE에서 토큰을 하나도 못 받은 expert는 그 step의 gradient가 전부 0이니, 이 값이 늘면 load balance가 나빠지는 신호입니다. 줄면 과적합 신호라고 하는데 이유는 안 적었습니다. 조절 수단은 expert bias update rate와 AdamW epsilon입니다.

## @flash-eval
평가는 결론만 보면, Kimi-K2와 DeepSeek-V3.2 Thinking과 대부분 비슷하고, SWE-Bench Verified와 LongBench V2는 오픈모델 중 가장 높습니다. 약점은 Arena-Hard Hard Prompt입니다. BrowseComp는 부록 C의 context 관리로 45.4에서 58.3까지 올렸는데, context를 30%만 써도 요약해서 줄이는 방식입니다. 저자 한 줄은 적게, 잘 관리된 context가 더 정확하다입니다.

## @summary
정리하면, MiMo는 한 RL에 도메인을 섞어서 다퉜고, Flash는 도메인별 teacher를 따로 키운 뒤 토큰 단위로 판단을 합쳤습니다. 수식은 RL과 같은 꼴이고 advantage만 teacher 점수로 바뀝니다. 결과는 teacher가 있는 도메인은 따라잡았고, see-saw는 일부 남았습니다.

