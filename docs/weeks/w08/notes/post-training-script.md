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

## @opd-concept
MOPD의 마지막 단계에서 실제로 무슨 일이 일어나는지 그림으로 보겠습니다. 수학 문제가 들어오면 수학 teacher가 배정됩니다. 먼저 student가 직접 답을 씁니다. 여기선 1 더하기 99에 50을 곱해서 5,000이라고 틀린 풀이입니다. 그다음 teacher가 이 토큰들을 그대로 읽으면서, 나라면 이 토큰을 얼마나 그럴듯하게 봤을지 확률을 매깁니다. 파란 막대가 student, 주황 막대가 teacher 확률입니다. 두 확률의 log 비율이 토큰 점수입니다. 앞부분은 teacher도 비슷하게 봐서 0 근처이고, 곱하기 50에서 teacher 확률이 확 떨어지니 점수가 음수가 됩니다. 핵심은 student가 직접 쓴 답, 즉 자기 실수 상황에서 배운다는 것이고 이게 on-policy입니다.

## @eq56
이제 이 그림을 식으로 보겠습니다. 식 5는 student가 쓴 토큰 위에서 앞 장의 토큰 점수, 즉 log 비율의 평균을 키우는 Reverse KL입니다. 이걸 θ로 미분한 gradient가 식 6인데, 토큰 점수 곱하기 log 확률의 gradient 꼴입니다. 아래 GRPO와 비교하면 꼴이 똑같고 advantage 자리만 다릅니다. GRPO는 응답 단위 정답 점수, MOPD는 토큰 단위 teacher 점수. 그래서 증류를 RL 학습 코드 그대로 돌립니다. 미분 과정은 부록에 있습니다.

## @surrogate
식 6은 이론상 gradient이고, 실제로 학습 코드에 넣는 건 식 7입니다. 달라진 건 색칠한 두 군데입니다. 파란색 sg는 stop-gradient, 이 값은 미분하지 말고 숫자로만 쓰라는 표시입니다. 토큰 점수 안에도 student 확률이 들어 있어서, 그대로 미분하면 점수까지 미분돼 식 6과 달라집니다. 그래서 점수는 고정하고 log 확률만 미분하게 만든 겁니다. 채점표는 그대로 두고 답안 쓰는 손만 고치는 셈입니다. 주황색 w_t는 엔진 차이 보정입니다. 실제 답은 빠른 추론 엔진이 쓰고 학습은 학습 엔진이 하는데, 같은 가중치라도 계산 방식이 달라 확률이 조금씩 다릅니다. 그 비율을 곱해 맞추고, 비율이 너무 크거나 작은 토큰은 0으로 버립니다.

## @eq9
마지막 식 9가 실제로 쓰는 보상입니다. 앞에서 본 teacher 토큰 점수에, 응답이 맞았는지를 보는 ORM advantage를 α배 해서 더합니다. ORM은 응답 끝에 한 번 매기는 점수인데, 학습할 땐 토큰마다 가중치가 필요해서 그 한 값을 모든 토큰에 똑같이 복사합니다. 그래서 틀린 풀이 안의 맞는 단계, 홀수는이나 50개도 같이 깎입니다. 이게 ORM의 약점이고, teacher 점수가 토큰마다 달라서 이걸 덜어 줍니다. 합을 보면 틀린 풀이에서도 곱하기 50 이후가 가장 크게 깎입니다. 즉 teacher 점수는 어디서 틀렸는지, ORM은 결국 맞았는지를 알려 줍니다. 숫자는 설명용이고 α 값은 논문에 없습니다.

## @table7
결과입니다. 왼쪽은 MOPD 전 student, 그 도메인 teacher, MOPD 후 점수입니다. teacher 옆 색은 그 도메인 teacher로 RL 모델을 썼는지, 다른 SFT 모델을 썼는지, student 자기 자신을 썼는지입니다. 오른쪽 첫 막대는 출발점 대비 변화인데, 글쓰기와 GPQA를 빼면 전부 올랐습니다. 두 번째 막대는 teacher 대비인데, 대부분 0 근처이거나 넘었고 크게 못 미친 건 두 개입니다. BrowseComp는 출발점보다 2.9 올랐지만, SFT 체크포인트가 51.7로 더 높아서 그만큼은 못 따라갔습니다. search RL도 했지만 BrowseComp의 teacher로는 SFT 모델을 썼고, 이유는 논문에 없습니다. 글쓰기는 teacher가 자기 자신이라 출발점보다 3.9 떨어진 겁니다. 저자는 최고 teacher 성능을 유지한다고 쓰지만, 이 두 곳에는 see-saw가 남아 있습니다.

## @flash-sft
나머지 범위는 짧게 보겠습니다. Flash SFT에서 저자는 gradient가 0인 파라미터 수, num-zeros를 봅니다. MoE에서 토큰을 하나도 못 받은 expert는 gradient가 전부 0이라, 이 값이 늘면 load balance가 나빠지는 신호입니다. 줄면 과적합이라는데 이유는 안 적었습니다. 조절 수단은 expert bias update rate와 AdamW epsilon입니다.

## @context
부록 C입니다. 256K까지 학습한 모델인데, 검색 agent에서는 context를 30%만 써도 요약하고 전체 기록은 파일로 빼 둡니다. 이렇게 해서 BrowseComp가 45.4에서 58.3이 됐습니다. 저자 한 줄은 적게, 잘 관리된 context가 더 정확하다입니다.

## @limits
마지막으로 Flash 이후 MOPD를 쓴 2026년 리포트들을 보면, 어려운 점이 세 가지로 모입니다. 첫째, teacher 만들기입니다. 도메인마다 RL로 teacher를 따로 키워야 하고, RL을 해도 teacher가 충분히 강하지 않으면, Table 7의 BrowseComp처럼 student도 약하게 남습니다. GLM-5는 순차 RL의 이전 단계 체크포인트를 그대로 teacher로 쓰고, Nemotron 3 Ultra는 갱신된 student에서 teacher를 다시 갈라 MOPD를 두 번 돌립니다. 둘째, agent 궤적이 길어질수록 student가 쓴 앞부분이 teacher가 본 적 없는 상황이 돼서 teacher 점수를 믿기 어렵습니다. KAT-Coder-V2.5와 Nemotron은 teacher 데이터로 먼저 SFT해서 출발점을 맞추고, KAT은 어긋난 토큰의 가중치를 낮춥니다. 셋째, 토큰 점수는 student가 실제로 쓴 토큰에만 붙어서, student가 거의 안 뽑는 추론 경로는 배울 수가 없습니다. Nemotron도 이건 아직 열린 문제라고 씁니다.

## @summary
처음 세 칸으로 정리하면, 문제는 한 RL 안에서 도메인이 간섭한다는 것, Flash의 답은 도메인 teacher를 따로 키운 뒤 토큰 단위로 판단을 합치는 것, 수식은 RL과 같은 꼴입니다. 결과는 best teacher가 RL인 도메인은 따라잡았고, 나머지는 일부 떨어졌습니다.

