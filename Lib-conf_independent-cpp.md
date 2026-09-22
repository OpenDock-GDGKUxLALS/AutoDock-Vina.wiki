# `src/lib/conf_independent.cpp`

## 개요
`conf_independent.cpp`는 `conf_independent.h`에 선언된 `conf_independent_inputs` 생성자(모델로부터 통계 계산)와, 각 `ConfIndependent` 파생 클래스의 `eval()` 구현을 담는다. 리간드의 회전 가능 결합 수, 중원자 수 등을 세는 실제 순회 로직과, 그 값들을 최종 에너지에 반영하는 수식이 여기 있다.

## 주요 구성요소

| 함수 | 역할 |
|---|---|
| `conf_independent_inputs::operator flv()` | 7개 멤버를 `flv`로 직렬화 |
| `conf_independent_inputs::num_bonded_heavy_atoms` | 특정 원자에 연결된 결합 중 수소가 아닌 원자 개수 계산 |
| `conf_independent_inputs::atom_rotors` | 원자에 연결된 결합 중 회전 가능(`rotatable`)하고, 비수소이며, 반대편 원자가 2개 이상의 중원자에 연결된(`CH3` 같은 말단 제외) 결합 수 |
| `conf_independent_inputs::conf_independent_inputs(const model&)` | 모델의 모든 리간드를 순회하며 통계치 계산 |
| `conf_independent_inputs::get_names()` | 통계 이름 목록 반환 |
| `read_iterator(flv::const_iterator&)` | 이터레이터에서 값을 읽고 전진(가중치 소비 헬퍼) |
| `conf_smooth_div(fl x, fl y)` | 0 나누기를 안전 처리하는 나눗셈(potentials.h의 `smooth_div`와 동일 로직의 독립 사본) |
| `num_tors_sqr::eval`, `num_tors_sqrt::eval`, `num_tors_div::eval` | 회전 결합 수 기반 보정(각각 제곱/제곱근/나눗셈) |
| `ligand_length::eval`, `num_ligands::eval`, `num_heavy_atoms_div::eval`, `num_heavy_atoms::eval`, `num_hydrophobic_atoms::eval` | 기타 통계 기반 보정 |
| `ad4_tors_add::eval` | `torsdof`에 가중치를 곱해 더함(AD42용) |

## 동작 방식
생성자는 모든 리간드(`m.get_ligand(i)`)의 원자 범위(`lig.begin`~`lig.end`)를 순회하며, 수소가 아닌 원자마다 `atom_rotors()`로 유효 회전 결합 수 `ar`을 구해 `num_tors += 0.5*ar`, `num_rotors`는 `ar>2`면 0.5, 아니면 `0.5*ar`로 누적한다(결합 하나가 양쪽 원자에서 두 번 카운트되므로 0.5를 곱해 보정). 동시에 소수성/수소결합 가능 원자 수, 중원자 수를 누적하고, `torsdof`(리간드의 `degrees_of_freedom`)와 `ligand_lengths_sum`(`model::ligand_length`)도 합산한다.

각 `ConfIndependent::eval`은 `read_iterator(i)`로 자신의 가중치를 읽은 뒤 값을 반환한다. 실제 Vina/Vinardo에 쓰이는 `num_tors_div::eval`은:
```
weight = 0.1 * (read_iterator(i) + 1);   // [0, 0.2]
return conf_smooth_div(x, 1 + weight * in.num_tors / 5.0);
```
즉 에너지 `x`를 "회전 가능 결합이 많을수록 커지는 분모"로 나눠, 유연한 리간드일수록 원래 에너지를 줄여(정규화) 결합 자유도에 대한 엔트로피 보정을 반영한다. AD42에 쓰이는 `ad4_tors_add::eval`은 `x + weight * in.torsdof`로 단순 가산 보정을 한다. 나머지(`num_tors_sqr`, `ligand_length` 등)는 현재 `scoring_function.h`의 세 프리셋에서는 사용되지 않지만 확장 가능하도록 구현되어 있다.

## 의존성
- include: `conf_independent.h`, `model.h`(리간드/원자/결합 접근)
- 이 파일을 포함하는 파일 없음(구현 파일)

## 참고
- [[Lib-conf_independent-h]] — 클래스 선언
- [[Lib-scoring_function-h]] — `SF_VINA`/`SF_VINARDO`는 `num_tors_div`, `SF_AD42`는 `ad4_tors_add`를 사용
