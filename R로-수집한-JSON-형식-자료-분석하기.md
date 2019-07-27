이 문서는 R로 자료 구조를 분석하고자 하는 문서입니다.

## 기본적인 셋팅

R에서 `getwd()`을 실행했을 때 작업 폴더가 끝부분이 다음과 같이 보여야 합니다.

```bash
.../KBO_data_analysis/KBO_data_analysis/data/sample
```

위와 같이 되었다면 아래와 같이 `dir()`을 실행했을 때 다음과 같이 보여야 합니다.

```R
> dir()
[1] "test_data.json"
```