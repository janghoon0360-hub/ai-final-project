# ai-final-project

## What
수면 기록 CSV를 읽어 낮잠·밤잠별 수면시간을 분석하는 파이썬 프로그램입니다.

## Why
수면 기록에 빈 값이나 "23:30~05:30" 같은 시간 구간이 섞여 있으면 손으로 합산하기 번거롭고 빠뜨리기 쉽습니다.

## How
```
git clone https://github.com/janghoon0360-hub/ai-final-project
cd ai-final-project
python3 main.py
```
Windows에서는 `python main.py`를 실행합니다.

테스트:
```
pip install pytest
pytest -v
```

## When
- 되는 것: 분류별 합계·건수·최댓값, 전체 평균, 시간 구간 환산, 빈 값 제외, 분류별 합계 CSV 저장(결과.csv)
- 안 되는 것: 명령어로 도메인 선택 (config.py를 수정해야 함), 그래프·창 표시

## Who
- 이름: 장훈
- 학번: 2026100342
- AI 사용: ChatGPT를 시간 구간 환산 코드, 테스트 작성에 사용. Claude를 README·reflection 초안 작성과 코드 이해에 사용
