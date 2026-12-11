# W08 Post-training 발표 대본

## @overview
제 파트는 MiMo와 MiMo-V2-Flash의 Post-training입니다. 두 논문을 시간순으로 봅니다. Part 1은 작년 5월 MiMo-7B입니다. SFT 후 RL로 수학과 코드를 키웠고, 그 과정에서 한 RL 안에 도메인을 섞으면 서로 간섭한다는 문제를 봤습니다. 가운데는 다른 논문들입니다. Qwen3도 같은 문제를 겪었고, 여러 능력을 합치는 방식은 네 가지로 나뉩니다. Part 2는 올해 1월 MiMo-V2-Flash입니다. 도메인마다 teacher를 따로 키우고 student 하나가 토큰 단위로 모두에게 배우는 MOPD로 답했습니다. 이 둘을 잇는 건 제 구성이고, Flash가 MiMo를 직접 인용하진 않습니다.

## @mimo-recipe
Part 1, MiMo입니다. 후학습은 Base에서 두 갈래였습니다. 하나는 SFT 없이 바로 RL한 RL-Zero, 다른 하나는 약 50만 샘플로 SFT한 뒤 RL한 최종 모델입니다. RL은 둘 다 같은 설정인데, 정답을 규칙으로 확인할 수 있는 수학 10만, 코드 3만 문제만 썼고 보상도 정답 여부뿐입니다. 알고리즘은 GRPO를 조금 고친 것이고 상세는 Alignment 파트에서 다룹니다. RL이 수학과 코드에 한정됐다는 점을 기억해 주세요.

## @mimo-final
Part 1을 마무리하는 MiMo-7B-RL 성적표입니다. 7B인데 수학과 코드는 o1-mini를 넘고, AIME 2025는 55.4로 이 표 최고입니다. 반대로 MMLU-Pro나 IF-Eval 같은 일반 능력은 GPT-4o보다 한참 낮습니다. RL을 수학과 코드에만 했으니 자연스러운 결과고, 그래서 Flash는 도메인을 넓혀야 했습니다.

## @flash-final
Part 2를 마무리하는 MiMo-V2-Flash 성적표입니다. 오픈모델 Kimi-K2, DeepSeek-V3.2와 비교하면 LongBench V2, SWE-Bench Multilingual, LiveCodeBench에서 앞서고, Arena-Hard Hard Prompt와 HMMT, BrowseComp는 뒤집니다. 앞서 Table 7에서 본 약한 도메인이 여기서도 약점으로 남아 있습니다.

## @mimo-sft-rl
두 갈래의 결과입니다. 파란 막대 RL-Zero도 base 대비 크게 오르지만, 주황 막대 SFT 후 RL이 세 벤치마크 모두 가장 높습니다. 저자 말로는 바로 RL하면 상승폭이 크고, SFT를 거치면 천장이 높습니다. 그런데 RL-Zero를 돌리다가 문제가 하나 보였습니다.

## @mimo-interfere
RL-Zero 후반, 2000에서 2500 step 사이에 코드 점수는 계속 오르는데 수학 점수는 흔들리면서 떨어졌습니다. 이 그림은 원문 문장을 그린 모식도입니다. 한 RL 안에 두 도메인을 섞으니 서로 다툰 겁니다. 저자는 원인을 수학 보상의 hacking으로 봤고, 처방은 더 좋은 수학 데이터였습니다. 반대로 SFT 후 RL에서는 두 도메인 모두 꾸준히 올랐다고 씁니다. 그러니 섞으면 무조건 다툰다는 뜻은 아닙니다. 학습 구조를 바꾼 건 Flash입니다.

## @seesaw
여기서 잠깐 다른 논문을 봅니다. MiMo만의 문제가 아닙니다. W04 Qwen3도 같은 걸 보고했습니다. Reasoning RL 뒤에 일반 과제 RL을 더 하니 tool use는 22점, 지시 따르기는 12점 올랐는데 AIME와 LiveCodeBench는 2점 넘게 떨어졌습니다. Qwen3는 범용성을 위해 이 trade-off를 받아들였다고 씁니다.

## @four-ways
그럼 여러 능력을 어떻게 합칠까요. 무엇을 합치느냐로 네 가지로 나눠 봤습니다. 첫째, 순서대로 이어 학습. 둘째, expert가 만든 데이터를 합쳐 SFT하는 오프라인 증류, W06 DeepSeek-V3와 GLM-4.5가 이렇습니다. 셋째, expert 가중치를 평균내는 merge, Cohere Command A입니다. 넷째, student가 직접 답을 쓰고 teacher가 토큰마다 채점하는 on-policy 증류입니다. Flash 저자는 앞의 세 방식은 trade-off가 생기거나 student가 자기 실수를 못 배운다고 비판하고, 넷째를 teacher 여러 개로 넓혔습니다.

## @mopd-stages
Part 2, MiMo-V2-Flash입니다. Flash의 답이 MOPD입니다. SFT로 기본기를 만들고, 도메인마다 따로 RL해서 teacher를 여섯 종류 만듭니다. 이 부분은 Alignment 파트입니다. 마지막에 student 하나가 직접 답을 쓰고, 그 질문 도메인의 teacher가 토큰마다 채점합니다. 증류된 student가 다시 teacher가 되는 순환도 가능하다고 합니다.

## @token-score
이제 학습 원리입니다. 토큰마다 채점한다는 게 무슨 뜻인지 예시로 보겠습니다. 1부터 99까지 홀수의 합을 student가 두 번 풀었습니다. 위는 맞고 아래는 1 더하기 99에 50을 곱해서 5,000이라고 틀렸습니다. 기존 RL의 ORM은 끝에 1점, 0점만 줍니다. 어디서 틀렸는지 모르죠. MOPD는 곱하기 50에서부터 음수가 찍힙니다. 숫자는 설명용입니다.

## @eq56
수식은 두 장입니다. 목표는 식 5, student가 쓴 토큰 위에서 teacher 확률 대 student 확률의 log를 키우는 Reverse KL입니다. 앞 장의 토큰 점수가 이 log 비율이에요. 이걸 미분하면 식 6, 토큰 점수 곱하기 log 확률의 gradient가 나옵니다. 아래 GRPO와 비교하면 꼴이 똑같고 advantage 자리만 다릅니다. GRPO는 응답 단위 정답 점수, MOPD는 토큰 단위 teacher 점수. 그래서 증류를 RL 코드 그대로 돌립니다. 유도는 부록에 있습니다.

## @eq789
실제 학습 식에는 두 가지가 더 붙습니다. 회색 w_t는 보정입니다. 답은 빠른 추론 엔진이 쓰고 학습은 학습 엔진이 하는데 둘의 확률이 조금 달라서, 그 비로 보정하고 너무 다른 토큰은 버립니다. 주황 A는 보상입니다. 기본 설정은 teacher 토큰 점수에 정답 여부 보상도 더합니다. α 값은 논문에 없습니다.

## @table7
결과입니다. MOPD 후 student 점수에서 도메인별 최고 teacher 점수를 뺀 값입니다. 대부분 0 근처이거나 양수, 즉 teacher를 따라잡거나 넘었습니다. 크게 떨어진 건 두 개, BrowseComp 6.3점과 창작 글쓰기 3.9점인데, 둘 다 파란색 RL teacher가 아닌 도메인입니다. 저자는 모든 도메인에서 최고 teacher 성능을 유지한다고 쓰지만, 표 안에서는 see-saw가 일부 남아 있습니다.

## @flash-sft
나머지 범위는 짧게 보겠습니다. Flash SFT에서 저자는 gradient가 0인 파라미터 수, num-zeros를 봅니다. MoE에서 토큰을 하나도 못 받은 expert는 gradient가 전부 0이라, 이 값이 늘면 load balance가 나빠지는 신호입니다. 줄면 과적합이라는데 이유는 안 적었습니다. 조절 수단은 expert bias update rate와 AdamW epsilon입니다.

## @context
부록 C입니다. 256K까지 학습한 모델인데, 검색 agent에서는 context를 30%만 써도 요약하고 전체 기록은 파일로 빼 둡니다. 이렇게 해서 BrowseComp가 45.4에서 58.3이 됐습니다. 저자 한 줄은 적게, 잘 관리된 context가 더 정확하다입니다.

## @summary
처음 세 칸으로 정리하면, 문제는 한 RL 안에서 도메인이 간섭한다는 것, Flash의 답은 도메인 teacher를 따로 키운 뒤 토큰 단위로 판단을 합치는 것, 수식은 RL과 같은 꼴입니다. 결과는 RL teacher가 있는 도메인은 따라잡았고, 나머지는 일부 떨어졌습니다.

