# diet-tracker

감량 식단 기록 페이지. `index.html` 하나로 동작하며, 운동하는 날/안 하는 날을 고르고 끼니별로 음식을 눌러 칼로리·탄단지를 계산합니다. 맨 위에서 날짜를 바꿔 지난 기록을 보고 고칠 수 있고, 아침 공복 체중은 그래프로 보여 주며 artifact db `weight/<날짜>` `{kg}`에 저장합니다. 버튼 끼니 기록은 `meals/<날짜>` `{day, meals}`에 저장됩니다. Claude에게 말한 음식은 Claude가 계산해 ✦ 표시로 올립니다(artifact db `log` 컬렉션: `{date, meal(b|l|d|s), name, kcal, c, p, f}`).
