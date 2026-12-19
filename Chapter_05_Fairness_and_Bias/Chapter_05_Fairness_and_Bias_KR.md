**Volume 00.08. AI and Civilization**

# 05. Fairness and Bias

## 05.00 Fairness Foundations

![](images/image1.png){width="7.268055555555556in" height="7.268055555555556in"}

공정성(Fairness)은 책임 있는 인공지능(Responsible AI)의 핵심 원칙으로, 지능형 시스템이 개인과 사회 집단을 정의롭고 형평성 있으며 차별하지 않는 방식으로 대우하도록 보장하는 것을 목표로 한다. 인공지능이 고용, 의료, 교육, 금융 및 공공 행정 분야의 의사결정에 점점 더 많은 영향을 미치면서, 공정성은 단순한 기술적 요구사항을 넘어 인간의 존엄성(Human Dignity), 사회 정의(Social Justice), 제도적 정당성(Institutional Legitimacy)을 구성하는 필수적인 기반이 되고 있다.

인공지능 시스템(Artificial Intelligence System)은 수학적 알고리즘을 기반으로 작동한다는 이유만으로 본질적으로 공정하거나 중립적인 것은 아니다. 인공지능의 동작은 학습 데이터(Training Data), 계산 아키텍처(Computational Architecture), 최적화 목표(Optimization Objective), 그리고 개발 과정 전반에 반영된 인간의 의사결정 특성을 반영한다. 따라서 인공지능 시스템은 기존의 사회적 불평등(Social Inequality)을 재현하거나 새로운 형태의 차별(Discrimination)을 발생시키고, 다양한 인구 집단에 걸쳐 역사적으로 형성된 불이익을 증폭시킬 수 있다.

공정성의 철학적 기반(Philosophical Foundation)은 정의(Justice), 평등(Equality), 개인의 권리(Individual Rights), 기회의 분배(Distribution of Opportunities)에 관한 오랜 논의에서 비롯된다. 다양한 윤리적 전통은 동등한 대우(Equal Treatment), 형평성 있는 결과(Equitable Outcome), 개인의 자유(Individual Freedom), 취약 계층(Vulnerable Population)의 보호 등 서로 다른 공정성의 측면을 강조한다. 이러한 관점은 인공지능이 인간 사회에서 어떠한 방식으로 작동해야 하는지를 결정하는 중요한 개념적 기반을 제공한다.

평등(Equality)과 형평성(Equity)은 밀접하게 관련되어 있지만 서로 구별되는 공정성의 개념이다. 평등은 개인에게 동일한 대우, 자원 또는 기회를 제공하는 것을 강조하는 반면, 형평성은 개인마다 서로 다른 환경에 놓여 있으며 상이한 형태의 지원이 필요할 수 있다는 사실을 인정한다. 모든 사람에게 동일한 의사결정 규칙(Decision Rule)을 적용하는 인공지능 시스템이라도 근본적인 사회적 조건과 역사적 불이익에 상당한 차이가 존재한다면 불공정한 결과를 초래할 수 있다.

개인 공정성(Individual Fairness)은 관련 특성이 유사한 개인들이 인공지능 시스템으로부터 유사한 의사결정 결과를 받아야 한다는 원칙을 기반으로 한다. 이러한 접근 방식은 정당한 차이를 반영하면서 관련성이 없거나 차별적인 요소를 배제할 수 있는 적절한 유사성(Similarity)의 정의를 요구한다. 그러나 어떠한 특성이 유사성 판단에 영향을 미쳐야 하는지를 결정하는 것은 적용 환경(Application Context)에 크게 의존하는 복잡한 윤리적·기술적 과제로 남아 있다.

집단 공정성(Group Fairness)은 다양한 인구통계학적 집단(Demographic Group) 또는 사회적으로 정의된 집단에 걸쳐 인공지능이 생성하는 의사결정과 결과의 분포에 초점을 맞춘다. 이는 성별, 민족적 배경, 연령, 장애 또는 사회경제적 배경(Socioeconomic Background)과 관련된 체계적 격차(Systematic Disparity)를 식별하는 것을 목표로 한다. 집단 공정성은 개별적인 의사결정을 분석하기보다는 지능형 시스템의 집단적 동작이 불균형한 이익이나 불이익을 발생시키는지를 평가한다.

분배적 공정성(Distributive Fairness)은 인공지능 기반 의사결정 시스템을 통해 혜택, 자원, 기회 및 위험이 어떠한 방식으로 배분되는지에 관한 개념이다. 절차적 공정성(Procedural Fairness)은 이러한 의사결정을 생성하는 과정이 일관되고 투명하며 편향되지 않았는지를 평가한다. 외견상 형평성 있는 결과가 반드시 불공정한 의사결정 과정을 정당화하는 것은 아니며, 일관된 절차 역시 체계적으로 불평등한 결과를 초래할 수 있으므로 두 가지 공정성의 측면은 모두 중요하다.

편향(Bias)은 인공지능 시스템의 동작, 예측 또는 의사결정에 영향을 미치는 체계적인 경향성(Systematic Tendency)을 의미한다. 통계적 편향(Statistical Bias)이 항상 윤리적 불공정성(Ethical Unfairness)과 동일한 것은 아니지만, 특정 형태의 편향은 차별적인 결과를 발생시킬 수 있다. 따라서 수학적 편향(Mathematical Bias), 인지적 편향(Cognitive Bias), 역사적 편향(Historical Bias), 사회적 차별(Societal Discrimination) 사이의 차이를 이해하는 것은 인공지능 개발 과정에서 의미 있는 공정성 요구사항(Fairness Requirement)을 수립하는 데 필수적이다.

공정성은 하나의 보편적인 수학적 정의(Universal Mathematical Definition)로 환원될 수 없다. 인구통계학적 동등성(Demographic Parity), 기회 균등(Equal Opportunity), 균등화된 오즈(Equalized Odds), 예측 동등성(Predictive Parity)과 같은 통계적 기준은 형평성 있는 의사결정에 대한 서로 다른 해석을 나타낸다. 집단별 근본적인 결과 분포(Outcome Distribution)가 서로 다른 경우 이러한 기준은 상충할 수 있으며, 특정 조건에서는 모든 공정성 목표를 동시에 충족하는 것이 수학적으로 불가능할 수 있다.

공정성과 예측 정확도(Predictive Accuracy) 사이의 관계는 인공지능 시스템 설계에 추가적인 복잡성을 가져온다. 전체적인 정확도(Aggregate Accuracy)만을 목표로 최적화된 모델은 전반적인 성능이 만족스럽더라도 과소 대표 집단(Underrepresented Population)에 대해서는 낮은 성능을 나타낼 수 있다. 반대로 공정성 제약조건(Fairness Constraint)을 도입하면 예측 성능이 변화할 수 있다. 책임 있는 인공지능 개발을 위해서는 각 응용 분야의 윤리적, 운영적, 사회적 맥락에서 이러한 상충 관계(Trade-off)를 평가해야 한다.

공정성은 지능형 시스템이 사용하는 정보의 품질(Quality)과 정당성(Legitimacy)에도 의존한다. 역사적 기록에는 교육, 의료, 고용 및 금융 자원에 대한 불평등한 접근성(Unequal Access)으로 형성된 패턴이 포함되어 있는 경우가 많다. 민감한 인구통계학적 속성(Sensitive Demographic Attribute)을 명시적으로 제거하더라도 다른 변수들이 간접적인 대리 변수(Proxy Variable)로 작용할 수 있다. 따라서 보호 대상 속성(Protected Attribute)을 제거하는 것만으로는 차별 없는 알고리즘 동작을 보장할 수 없다.

교차적 공정성(Intersectional Fairness)은 개인이 동시에 여러 인구통계학적 집단과 사회적 집단에 속할 수 있다는 사실을 인정하는 개념이다. 각각의 특성을 독립적으로 평가할 때는 발견되지 않는 차별이 여러 특성 사이의 상호작용(Interaction)을 통해 발생할 수 있다. 따라서 광범위한 인구통계학적 범주(Demographic Category)에서 허용 가능한 공정성을 나타내는 인공지능 시스템이라도 여러 특성의 교차를 통해 정의된 소규모 집단에서는 상당한 격차를 나타낼 수 있다.

맥락적 공정성(Contextual Fairness)은 적절한 공정성 요구사항이 응용 분야(Application Domain), 제도적 환경(Institutional Environment), 문화적 환경(Cultural Setting)에 따라 달라진다는 점을 강조한다. 의료 진단(Medical Diagnosis)에 적합한 공정성 기준이 인력 채용, 대출 심사 또는 형사 사법(Criminal Justice) 분야에서는 적절하지 않을 수 있다. 따라서 개발자는 공정성 목표를 정의하기 전에 인공지능 시스템의 목적, 의사결정의 결과, 그리고 영향을 받는 개인들의 정당한 기대를 이해해야 한다.

공정성은 기계학습 모델(Machine Learning Model)의 독립적인 특성이라기보다는 근본적으로 사회기술적 속성(Sociotechnical Property)이다. 데이터 수집(Data Collection), 문제 정의(Problem Formulation), 모델 개발(Model Development), 배포 환경(Deployment Environment), 조직 정책(Organizational Policy), 인간의 감독(Human Oversight)은 인공지능 시스템이 공정하게 작동하는지를 종합적으로 결정한다. 지능형 시스템을 도입하는 기관이 지속적으로 차별적인 관행을 재현한다면 기술적 개선만으로는 구조적 불평등(Structural Inequality)을 해결할 수 없다.

공정성을 확립하기 위해서는 인공지능의 전체 생애주기(AI Lifecycle)에 걸쳐 지속적인 평가(Continuous Evaluation)가 이루어져야 한다. 개발자는 데이터 편향(Data Bias)을 분석하고, 알고리즘 편향(Algorithmic Bias)을 식별하며, 적절한 공정성 측정(Fairness Measurement) 방법을 선택하고, 효과적인 편향 완화(Bias Mitigation) 전략을 구현해야 한다. 인구 집단의 특성, 제도적 관행, 환경적 조건의 변화로 인해 초기 개발 단계에서 발견되지 않았던 새로운 격차가 발생할 수 있으므로 배포 후 모니터링(Post-deployment Monitoring) 역시 중요하다.

궁극적으로 공정성은 인공지능(Artificial Intelligence), 인권(Human Rights), 문명의 지속 가능한 발전(Sustainable Development of Civilization)을 연결하는 필수적인 기반을 제공한다. 공정한 인공지능 시스템(Fair AI System)을 구축하기 위해서는 수학적 엄밀성(Mathematical Rigor), 윤리적 추론(Ethical Reasoning), 제도적 책무성(Institutional Accountability), 의미 있는 인간의 참여(Human Participation)를 통합해야 한다. 그 궁극적인 목표는 단순히 측정 가능한 편향을 제거하는 것이 아니라 기술적 진보(Technological Progress)가 부당한 사회적 불평등을 강화하지 않으면서 인간의 기회를 확대하도록 보장하는 것이다.

## 05.01 Data Bias

![](images/image2.png){width="7.268055555555556in" height="7.268055555555556in"}

데이터 편향(Data Bias)은 인공지능 시스템(Artificial Intelligence System)을 개발하는 데 사용되는 정보에 존재하는 체계적인 왜곡(Systematic Distortion), 불균형(Imbalance) 또는 부정확성(Inaccuracy)을 의미한다. 기계학습 모델(Machine Learning Model)은 학습 데이터셋(Training Dataset)에서 패턴을 식별함으로써 지식을 획득하므로, 이러한 데이터셋의 특성은 모델의 동작에 직접적인 영향을 미친다. 따라서 편향된 데이터는 다양한 인구 집단과 운영 환경에서 부정확한 예측, 차별적인 의사결정 및 불균등한 성능을 초래할 수 있다.

데이터(Data)는 현실을 완전히 객관적으로 표현한 것이 아니라 인간의 활동, 제도적 절차(Institutional Process), 측정 장비(Measurement Instrument), 기술적 인프라(Technological Infrastructure)를 통해 생성된 관측 정보의 집합이다. 모든 데이터셋에는 어떠한 정보를 수집해야 하는지, 어떠한 인구 집단을 포함해야 하는지, 그리고 관측 결과를 어떻게 해석해야 하는지에 관한 의사결정이 반영되어 있다. 이러한 의사결정은 기계학습 알고리즘(Machine Learning Algorithm)이 적용되기 이전부터 체계적인 왜곡을 발생시킬 수 있다.

역사적 편향(Historical Bias)은 수집된 데이터가 구조적 불평등(Structural Inequality)과 차별적 관행(Discriminatory Practice)을 포함하는 현재 또는 과거의 사회적 조건을 정확하게 반영할 때 발생한다. 예를 들어 고용 기록(Employment Record)은 역사적으로 존재했던 성별 차별을 반영할 수 있으며, 금융 기록(Financial Record)에는 신용에 대한 불평등한 접근 패턴이 포함될 수 있다. 이러한 정보를 기반으로 학습된 모델은 기초 데이터셋이 통계적으로 정확하더라도 역사적으로 형성된 불이익을 재현할 수 있다.

대표성 편향(Representation Bias)은 특정 인구 집단, 특성 또는 환경적 조건이 데이터셋 내에서 충분하게 표현되지 않을 때 발생한다. 기계학습 모델은 일반적으로 학습 과정에서 빈번하게 등장하는 패턴에 대해 더욱 효과적인 성능을 나타낸다. 따라서 과소 대표 집단(Underrepresented Population)은 전체 데이터셋에 대한 성능이 만족스러운 수준이더라도 더 높은 예측 오류(Prediction Error), 낮은 인식 정확도(Recognition Accuracy) 또는 부적절한 자동화 의사결정(Automated Decision)을 경험할 수 있다.

선택 편향(Selection Bias)은 관측 대상을 선택하는 과정에서 특정 인구 집단이나 특성이 체계적으로 선호될 때 발생한다. 특정 지리적 지역(Geographic Region), 디지털 플랫폼(Digital Platform), 의료 기관(Healthcare Institution) 또는 경제적 집단에서 수집된 데이터셋은 서로 다른 환경에 놓인 개인들을 배제할 수 있다. 이러한 선택 메커니즘(Selection Mechanism)은 실제와 다른 통계적 관계(Statistical Relationship)를 형성하고, 인공지능 시스템이 기존 학습 환경을 넘어 일반화(Generalization)할 수 있는 능력을 저하시킬 수 있다.

표본 추출 편향(Sampling Bias)은 수집된 표본이 목표 모집단(Target Population)의 특성을 적절하게 반영하지 못하는 밀접하게 관련된 문제이다. 편의 표본 추출(Convenience Sampling), 자발적 참여(Voluntary Participation), 불완전한 모집단 포괄 범위(Incomplete Coverage), 불균등한 표본 추출 확률(Unequal Sampling Probability)은 상당한 왜곡을 발생시킬 수 있다. 근본적인 데이터 수집 방법론(Collection Methodology)이 관련 관측 대상을 지속적으로 배제한다면 데이터셋의 규모를 확대하는 것만으로는 표본 추출 편향을 제거할 수 없다.

측정 편향(Measurement Bias)은 측정 장비, 절차 또는 조작적 정의(Operational Definition)가 특정 특성을 체계적으로 부정확하게 표현할 때 발생한다. 의료 장비(Medical Device), 시각 센서(Visual Sensor), 평가 시스템(Assessment System), 행동 모니터링 기술(Behavioral Monitoring Technology)은 인구 집단에 따라 서로 다른 측정 정확도(Measurement Accuracy)를 나타낼 수 있다. 이러한 측정상의 차이는 학습 데이터셋에 내재화되어 이후 인공지능이 생성하는 예측의 신뢰성(Reliability)과 공정성(Fairness)에 영향을 미칠 수 있다.

레이블링 편향(Labeling Bias)은 인간 주석 작업자(Human Annotator) 또는 자동화된 레이블링 메커니즘(Automated Labeling Mechanism)이 학습 사례에 일관성이 없거나 주관적이고 차별적인 레이블(Label)을 부여할 때 발생한다. 인간의 판단은 문화적 배경, 개인적 경험, 제도적 지침(Institutional Guideline), 인지적 편향(Cognitive Bias)의 영향을 받는다. 주관적인 해석이 객관적인 정답 데이터(Ground Truth)로 취급되면 지도학습 시스템(Supervised Learning System)은 이러한 가정을 내재화하고 대규모 계산을 통해 재현할 수 있다.

집계 편향(Aggregation Bias)은 이질적인 인구 집단(Heterogeneous Population)을 나타내는 데이터를 하나의 통계 모델(Statistical Model)이 모든 개인을 적절하게 설명할 수 있다는 가정하에 통합할 때 발생한다. 입력 변수(Input Variable)와 목표 결과(Target Outcome) 사이의 관계는 인구통계학적 집단이나 환경적 조건에 따라 상당한 차이를 나타낼 수 있다. 이러한 차이를 무시하면 전체적인 성능(Aggregate Performance)은 허용 가능한 수준에 도달하지만 특정 하위 집단(Subpopulation)에 대해서는 체계적으로 실패하는 모델이 생성될 수 있다.

결측 데이터 편향(Missing Data Bias)은 정보의 부재가 특정 인구 집단, 특성 또는 결과와 체계적으로 연관되어 있을 때 발생한다. 디지털 기술(Digital Technology), 의료 서비스(Healthcare Service) 또는 공식 금융 기관(Formal Financial Institution)에 대한 접근성이 제한된 개인은 상대적으로 적은 관측 기록을 생성할 수 있다. 이러한 결측 관측값(Missing Observation)을 무작위로 발생한 것으로 취급하면 통계 분석(Statistical Analysis)이 왜곡되고, 이미 충분하게 대표되지 못한 인구 집단의 불이익이 더욱 심화될 수 있다.

대리 변수 편향(Proxy Bias)은 외견상 중립적인 변수가 민감한 인구통계학적 특성(Sensitive Demographic Characteristic)이나 역사적 불평등을 간접적으로 내포할 때 발생한다. 지리적 위치(Geographic Location), 교육적 배경(Educational Background), 구매 행동(Purchasing Behavior), 고용 이력(Employment History)은 민족적 배경이나 사회경제적 지위(Socioeconomic Status)와 같은 보호 대상 속성(Protected Attribute)과 상관관계를 가질 수 있다. 명시적인 인구통계학적 정보를 제거하더라도 기계학습 시스템이 상관관계를 가진 특성(Correlated Feature)을 통해 이러한 관계를 재구성하는 것을 방지할 수는 없다.

시간적 편향(Temporal Bias)은 과거의 데이터셋이 현재의 인구 집단, 행동 양식 또는 환경적 조건을 더 이상 정확하게 반영하지 못할 때 발생한다. 경제적 변화(Economic Transformation), 인구통계학적 변화(Demographic Change), 기술적 발전(Technological Development), 사회적 규범(Social Norm)의 변화는 학습 데이터에 포함된 관계를 변화시킬 수 있다. 주기적인 재평가(Periodic Reassessment)가 이루어지지 않으면 인공지능 시스템은 시대에 뒤떨어진 가정을 지속적으로 적용하여 점차 부정확하거나 불공정한 의사결정을 생성할 수 있다.

대규모 기반 모델(Large-scale Foundation Model)은 학습 데이터셋에 디지털 환경에서 수집된 방대한 양의 이질적인 정보(Heterogeneous Information)가 포함되는 경우가 많으므로 데이터 편향의 추가적인 측면을 발생시킨다. 인터넷 규모의 말뭉치(Internet-scale Corpus)는 지배적인 언어, 문화적 관점(Cultural Perspective), 지리적 지역 및 사회적 서사(Social Narrative)를 불균형하게 반영할 수 있다. 결과적으로 생성형 인공지능 시스템(Generative AI System)은 이러한 정보 출처에 내재된 고정관념(Stereotype), 문화적 가정(Cultural Assumption), 불균등한 표현을 재현할 수 있다.

데이터 편향은 인공지능이 생성한 의사결정이 이후의 모델 개발을 위해 수집되는 정보에 영향을 미칠 때 피드백 루프(Feedback Loop)를 통해서도 전파될 수 있다. 자동화된 채용(Automated Recruitment), 추천(Recommendation), 대출 심사(Lending), 예측 평가(Predictive Assessment) 시스템은 미래의 기회와 관측 가능한 행동에 영향을 미칠 수 있다. 이러한 결과로 생성된 데이터셋을 기반으로 모델을 재학습(Retraining)하면 이전의 격차가 강화되어 알고리즘에 의해 매개되는 불평등(Algorithmically Mediated Inequality)이 자기 지속적인 순환 구조를 형성할 수 있다.

데이터 편향을 식별하기 위해서는 데이터셋의 출처 및 이력(Dataset Provenance), 모집단 포괄 범위(Population Coverage), 인구통계학적 분포(Demographic Distribution), 주석 일관성(Annotation Consistency), 결측 정보(Missing Information), 역사적 맥락(Historical Context)을 체계적으로 검토해야 한다. 데이터셋 문서화(Dataset Documentation), 탐색적 데이터 분석(Exploratory Data Analysis), 하위 집단 평가(Subgroup Evaluation), 영향을 받는 공동체와의 협의는 상호 보완적인 관점을 제공한다. 이러한 활동은 정당한 통계적 변동(Statistical Variation)과 공정성을 저해할 수 있는 체계적인 왜곡을 구별하는 데 도움이 된다.

궁극적으로 데이터 편향을 해결하기 위해서는 데이터셋의 품질(Dataset Quality)이 통계적 정확성(Statistical Accuracy)과 계산적 유용성(Computational Usefulness)뿐만 아니라 대표성(Representativeness), 맥락적 타당성(Contextual Validity), 윤리적 정당성(Ethical Legitimacy)을 포함한다는 사실을 인식해야 한다. 책임 있는 데이터 엔지니어링(Responsible Data Engineering)은 기술적 검증(Technical Validation), 포용적인 데이터 수집 관행(Inclusive Collection Practice), 투명한 문서화(Transparent Documentation), 지속적인 모니터링(Continuous Monitoring)을 통합해야 한다. 공정한 인공지능(Fair AI)은 누구의 경험이 데이터에 반영되고, 누구의 경험이 배제되며, 이러한 차이가 자동화된 의사결정에 어떠한 영향을 미치는지를 이해하는 것에서 시작된다.

## 05.02 Algorithmic Bias

![](images/image3.png){width="7.268055555555556in" height="7.268055555555556in"}

알고리즘 편향(Algorithmic Bias)은 인공지능 알고리즘(Artificial Intelligence Algorithm)이 생성하는 예측(Prediction), 분류(Classification), 추천(Recommendation) 또는 의사결정(Decision-making)에서 나타나는 체계적이고 잠재적으로 불공정한 경향성을 의미한다. 편향된 학습 데이터(Biased Training Data)는 불공정성의 중요한 원인이지만, 알고리즘 편향은 계산 시스템(Computational System)에 내재된 모델 아키텍처(Model Architecture), 수학적 가정(Mathematical Assumption), 최적화 목표(Optimization Objective), 특성 선택(Feature Selection), 의사결정 메커니즘(Decision-making Mechanism)에서도 발생할 수 있다.

인공지능 알고리즘은 인간 사회와 물리적 세계의 복잡한 측면을 단순화하는 수학적 표현(Mathematical Representation)을 통해 작동한다. 이러한 표현에는 어떠한 변수가 관련성이 있는지, 변수 간 관계를 어떻게 모델링해야 하는지, 어떠한 결과를 최적화해야 하는지에 관한 가정이 필연적으로 포함된다. 이러한 가정이 개인이나 인구 집단 사이의 중요한 차이를 적절하게 반영하지 못하면 알고리즘의 의사결정은 체계적으로 불균등한 결과(Systematically Unequal Outcome)를 초래할 수 있다.

최적화 편향(Optimization Bias)은 기계학습 알고리즘(Machine Learning Algorithm)의 목적 함수(Objective Function)가 특정 성능 지표(Performance Indicator)를 우선시하면서 사회적으로 중요한 다른 고려사항을 간과할 때 발생한다. 예를 들어 직원 유지율(Employee Retention)만을 목표로 최적화된 채용 모델(Recruitment Model)은 고용 이력에 구조적 불평등(Structural Inequality)이 반영된 적격 지원자에게 불이익을 줄 수 있다. 수학적 최적화(Mathematical Optimization)는 본질적으로 윤리적 정당성(Ethical Legitimacy)이나 형평성 있는 대우(Equitable Treatment)를 보장하지 않는다.

특성 선택 편향(Feature Selection Bias)은 알고리즘의 의사결정에 사용하도록 선택된 변수가 특정 인구 집단에 불균형한 이익이나 불이익을 제공할 때 발생한다. 지리적 위치(Geographic Location), 교육 자격(Educational Qualification), 고용 이력(Employment History), 금융 행동(Financial Behavior)과 같은 특성은 민감한 인구통계학적 특성(Sensitive Demographic Characteristic)을 간접적으로 내포할 수 있다. 보호 대상 속성(Protected Attribute)을 제외하더라도 알고리즘은 차별적 관계를 재현하는 통계적 상관관계(Statistical Correlation)를 활용할 수 있다.

모델 아키텍처(Model Architecture)는 표현 능력(Representational Capacity), 귀납적 가정(Inductive Assumption), 학습 메커니즘(Learning Mechanism)의 차이를 통해 알고리즘 편향을 발생시킬 수 있다. 지배적인 통계적 패턴(Dominant Statistical Pattern)을 포착하도록 설계된 모델은 소수 집단(Minority Population)이나 일반적이지 않은 상황을 충분하게 표현하지 못할 수 있다. 따라서 아키텍처의 한계(Architectural Limitation)는 체계적인 성능 격차(Systematic Performance Disparity)를 발생시킬 수 있으며, 특히 이질적인 인구 집단(Heterogeneous Population)에 상당히 다른 표현 방식이 요구되는 경우 이러한 문제가 더욱 두드러진다.

손실 함수(Loss Function)는 기계학습 알고리즘이 학습 사례(Training Example) 전반에 걸쳐 예측 오류(Prediction Error)를 어떠한 방식으로 분포시키는지를 결정하는 데 중요한 역할을 한다. 일반적인 손실 함수는 인구통계학적 집단(Demographic Group) 사이의 오류 분포(Error Distribution)를 명시적으로 고려하지 않고 전체 오류(Aggregate Error)를 최소화한다. 결과적으로 알고리즘은 높은 전체 정확도(Overall Accuracy)를 달성하면서도 과소 대표 집단(Underrepresented Population)이나 일반적이지 않은 특성을 가진 개인에게 불균형하게 높은 오류율(Error Rate)을 나타낼 수 있다.

의사결정 임계값 편향(Decision Threshold Bias)은 연속적인 모델 예측값(Continuous Model Prediction)이 사전에 정의된 임계값(Predefined Threshold)을 통해 이산적인 분류(Discrete Classification) 또는 운영상 의사결정(Operational Decision)으로 변환될 때 발생한다. 동일한 임계값(Uniform Threshold)은 서로 다른 점수 분포(Score Distribution)를 가진 인구 집단에서 상이한 위양성률(False Positive Rate)과 위음성률(False Negative Rate)을 발생시킬 수 있다. 따라서 임계값 선택(Threshold Selection)은 자동화 시스템의 예측 성능(Predictive Performance)과 공정성(Fairness) 모두에 영향을 미치는 중요한 설계 결정이다.

순위화 및 추천 알고리즘(Ranking and Recommendation Algorithm)은 정보의 가시성(Visibility), 접근성(Accessibility), 우선순위(Prioritization)를 결정함으로써 독특한 형태의 알고리즘 편향을 발생시킨다. 인기도(Popularity), 사용자 참여도(Engagement), 상업적 수익(Commercial Revenue)을 목표로 최적화된 시스템은 기존의 콘텐츠 제공자(Content Provider)를 체계적으로 우대하면서 신규 참여자나 소수 집단 참여자의 노출 기회(Exposure)를 감소시킬 수 있다. 이러한 메커니즘은 경제적 기회(Economic Opportunity), 문화적 대표성(Cultural Representation), 공적 담론(Public Discourse)에 영향을 미칠 수 있다.

알고리즘 편향은 자동화된 의사결정(Automated Decision-making)과 인간 행동(Human Behavior) 사이의 피드백 루프(Feedback Loop)를 통해 자기 강화적(Self-reinforcing) 특성을 나타낼 수 있다. 추천 시스템(Recommendation System)은 사용자의 선호도(User Preference)에 영향을 미치며, 예측 시스템(Predictive System)은 개인에게 제공되는 기회에 영향을 미친다. 이후의 학습 과정에서 이러한 상호작용을 통해 생성된 데이터가 사용되면 기존의 알고리즘 경향성(Algorithmic Tendency)이 점진적으로 강화되어 지속적이고 갈수록 해결하기 어려운 격차를 발생시킬 수 있다.

생성형 인공지능(Generative AI)은 사전학습 목표(Pretraining Objective), 어텐션 메커니즘(Attention Mechanism), 디코딩 전략(Decoding Strategy), 지시 튜닝(Instruction Tuning), 선호도 최적화(Preference Optimization)를 통해 추가적인 형태의 알고리즘 편향을 발생시킬 수 있다. 대규모 언어 모델(Large Language Model, LLM)은 고정관념에 기반한 연관성(Stereotypical Association), 문화적으로 불균형한 설명(Culturally Unbalanced Explanation), 인구통계학적 맥락에 따라 일관성이 없는 응답을 생성할 수 있다. 이러한 동작은 학습된 표현(Learned Representation)과 이후의 알고리즘 처리(Algorithmic Processing) 사이의 상호작용을 반영한다.

알고리즘 편향은 자동화된 의사결정이 인권(Human Rights), 경제적 기회(Economic Opportunity), 개인의 안녕(Personal Well-being)에 직접적인 영향을 미치는 고위험 응용 분야(High-stakes Application)에서 특히 중요하다. 신용 평가(Credit Scoring), 의료 진단(Medical Diagnosis), 인력 채용(Recruitment), 보험 심사(Insurance Assessment), 공공 행정(Public Administration) 분야에서는 의사결정 메커니즘에 대한 신중한 평가가 요구된다. 상대적으로 작은 체계적 격차(Systematic Disparity)라도 대규모로 배포될 경우 상당한 사회적 결과(Societal Consequence)를 초래할 수 있다.

의도적 차별(Intentional Discrimination)과 비의도적 알고리즘 차별(Unintended Algorithmic Discrimination)을 구별하는 것은 자동화된 불공정성(Automated Unfairness)을 이해하는 데 필수적이다. 개발자는 차별적인 의도 없이 시스템을 구축할 수 있지만, 개발 과정에서 이루어진 설계 선택(Design Choice)은 특정 집단에 체계적으로 불리한 결과를 발생시킬 수 있다. 따라서 알고리즘 공정성(Algorithmic Fairness)을 평가하기 위해서는 시스템 설계자의 의도에만 의존하기보다는 실제 의사결정 패턴(Decision Pattern)과 그 결과를 검토해야 한다.

알고리즘 편향을 식별하기 위해서는 다양한 인구통계학적 집단, 운영 시나리오(Operational Scenario), 의사결정 경계(Decision Boundary)에 걸쳐 모델의 동작(Model Behavior)을 검토해야 한다. 하위 집단 성능 분석(Subgroup Performance Analysis), 반사실적 테스트(Counterfactual Testing), 민감도 분석(Sensitivity Analysis), 통제 실험(Controlled Experiment)은 체계적인 격차를 발견하는 데 도움이 된다. 그러나 통계적 차이(Statistical Difference)만으로 차별이 존재한다고 단정할 수는 없으며, 이러한 차이를 해석하기 위해서는 적절한 맥락적 분석(Contextual Analysis), 인과적 분석(Causal Analysis), 윤리적 분석(Ethical Analysis)이 필요하다.

알고리즘 투명성(Algorithmic Transparency)과 설명 가능성(Explainability)은 영향력 있는 특성(Influential Feature), 학습된 관계(Learned Relationship), 예측 메커니즘(Prediction Mechanism)을 드러냄으로써 불공정한 의사결정에 대한 조사를 지원할 수 있다. 그러나 설명 가능한 알고리즘(Explainable Algorithm)이 반드시 공정한 알고리즘(Fair Algorithm)인 것은 아니다. 자동화된 의사결정이 정당한 공정성 요구사항(Fairness Requirement)을 충족하는지 판단하기 위해서는 설명을 경험적 평가(Empirical Evaluation), 독립적 감사(Independent Auditing), 실질적인 책무성 메커니즘(Accountability Mechanism)과 결합해야 한다.

알고리즘 편향을 해결하기 위해서는 문제 정의(Problem Formulation), 모델 선택(Model Selection), 목적 함수 설계(Objective Function Design), 최적화 절차(Optimization Procedure), 배포 정책(Deployment Policy)에 공정성에 대한 고려사항을 통합해야 한다. 공정성 인식 학습(Fairness-aware Learning), 제약 최적화(Constrained Optimization), 신중하게 평가된 의사결정 규칙(Decision Rule)은 유해한 격차(Harmful Disparity)를 감소시키기 위한 기술적 메커니즘을 제공한다. 이러한 접근 방식의 효과는 응용 분야별 요구사항(Application-specific Requirement)과 잠재적인 비의도적 결과(Unintended Consequence)를 고려하여 평가해야 한다.

궁극적으로 알고리즘 편향은 계산적 지능(Computational Intelligence)이 그 설계와 구현의 기반이 되는 인간의 판단(Human Judgment)으로부터 분리될 수 없다는 사실을 보여준다. 알고리즘은 수학적 목표(Mathematical Objective)를 사회에 잠재적으로 중대한 영향을 미치는 운영상 의사결정(Operational Decision)으로 변환하는 도구이다. 공정한 인공지능(Fair AI)을 구축하기 위해서는 계산 효율성(Computational Efficiency), 예측 정확도(Predictive Accuracy), 기술적 확장성(Technological Scalability)이 인간의 존엄성(Human Dignity), 형평성 있는 대우(Equitable Treatment), 사회 정의(Social Justice)와 일관성을 유지하도록 보장해야 한다.

## 05.03 Measuring Fairness

![](images/image4.png){width="7.268055555555556in" height="7.268055555555556in"}

인공지능에서 공정성 측정(Measuring Fairness)은 자동화 시스템(Automated System)이 개인과 인구 집단에 걸쳐 형평성 있고 일관되며 차별하지 않는 결과를 생성하는지를 평가하는 과정이다. 주로 예측 정확도(Predictive Accuracy)나 계산 효율성(Computational Efficiency)을 평가하는 기존의 성능 지표(Performance Metric)와 달리, 공정성 측정은 알고리즘 의사결정(Algorithmic Decision-making)과 관련된 혜택, 기회, 오류 및 위험이 사회 전반에 걸쳐 어떠한 방식으로 분배되는지를 분석한다.

공정성 측정은 인공지능 시스템의 의도된 목적(Intended Purpose)을 정의하고, 영향을 받는 인구 집단(Affected Population)을 식별하며, 어떠한 격차(Disparity)가 윤리적 또는 운영적으로 중요한지를 결정하는 것에서 시작된다. 잘못된 의사결정의 결과는 응용 분야마다 상당한 차이가 있으므로 서로 다른 공정성 해석이 요구된다. 따라서 의미 있는 평가 프레임워크(Evaluation Framework)는 수학적 측정(Mathematical Measurement)을 사회적 기대(Social Expectation), 제도적 책임(Institutional Responsibility), 인권(Human Rights)과 연결해야 한다.

인구통계학적 동등성(Demographic Parity)은 서로 다른 인구 집단이 근본적인 특성이나 실제 결과와 관계없이 대략적으로 동일한 비율로 유리한 의사결정(Favorable Decision)을 받는지를 측정한다. 예를 들어 인력 채용(Recruitment)에서 인구통계학적 동등성은 서로 다른 인구통계학적 집단(Demographic Group)에 속하는 지원자들이 유사한 비율로 선발되는지를 평가한다. 이러한 지표는 기회 접근성(Access to Opportunity)의 격차를 발견할 수 있지만, 개별적인 의사결정이 정당한지를 독립적으로 입증하지는 못한다.

불균형 영향(Disparate Impact)은 인구통계학적 집단 사이에서 유리한 의사결정 비율의 상대적 차이(Relative Difference)를 측정한다. 일반적으로 불이익을 받는 집단(Disadvantaged Group)의 선발률(Selection Rate)을 기준 집단(Reference Group)의 선발률로 나눈 비율로 표현된다. 특정 고용 환경에서 사용되는 5분의 4 규칙(Four-fifths Rule)에 따르면 이 비율이 0.8 미만일 경우 잠재적인 공정성 문제가 존재할 수 있음을 나타낸다. 그러나 이러한 임계값(Threshold)이 불법적인 차별(Unlawful Discrimination)을 입증하는 보편적인 기준이 되는 것은 아니다.

기회 균등(Equal Opportunity)은 서로 다른 인구통계학적 집단에 속하는 적격 개인(Qualified Individual)이 유리한 의사결정을 받을 확률이 유사한지를 평가한다. 이러한 기준은 집단 간 진양성률(True Positive Rate, TPR)의 동등성에 초점을 맞춘다. 예를 들어 의료 진단(Medical Diagnosis)에서 기회 균등은 실제로 특정 질병을 가진 환자들이 인구통계학적 배경(Demographic Background)과 관계없이 해당 질병을 정확하게 진단받을 확률이 유사해야 한다는 것을 의미한다.

균등화된 오즈(Equalized Odds)는 인구통계학적 집단 사이에서 진양성률(True Positive Rate, TPR)과 위양성률(False Positive Rate, FPR)이 모두 유사하도록 요구함으로써 기회 균등의 개념을 확장한다. 이러한 접근 방식은 실제 정답(Ground Truth)이 양성(Positive)인 개인과 음성(Negative)인 개인 사이에서 분류 오류(Classification Error)가 어떠한 방식으로 분포하는지를 평가한다. 균등화된 오즈는 잘못된 승인(Incorrect Acceptance)과 잘못된 거부(Incorrect Rejection)가 모두 상당한 경제적, 의료적 또는 사회적 결과를 초래할 수 있는 상황에서 특히 중요하다.

예측 동등성(Predictive Parity)은 서로 다른 인구통계학적 집단에 걸쳐 양성 예측(Positive Prediction)이 유사한 수준의 신뢰성(Reliability)을 가지는지를 평가한다. 이는 일반적으로 정밀도(Precision)라고 불리는 양성 예측도(Positive Predictive Value, PPV)가 집단 간에 대략적으로 동일할 것을 요구한다. 보정(Calibration)은 이와 관련되지만 구별되는 측정 방법으로, 동일한 예측 확률(Predicted Probability)을 부여받은 개인들이 서로 다른 인구 집단에서도 유사한 실제 관측 결과 빈도(Observed Outcome Frequency)를 나타내는지를 평가한다.

개인 공정성(Individual Fairness)은 관련 특성에 따라 유사한 개인들이 유사한 알고리즘 의사결정을 받는지를 평가한다. 이러한 접근 방식은 일반적으로 개인의 특성과 이에 대응하는 모델 출력(Model Output)을 비교하는 거리 함수(Distance Function) 또는 유사도 지표(Similarity Metric)를 활용한다. 개인 공정성 평가의 효과는 선택된 유사성 표현(Similarity Representation)이 차별적 가정(Discriminatory Assumption)이나 역사적 불평등(Historical Inequality)을 포함하지 않으면서 정당한 차이를 적절하게 반영하는지에 크게 의존한다.

반사실적 공정성(Counterfactual Fairness)은 적절한 인과 모델(Causal Model) 내에서 개인의 보호 대상 특성(Protected Characteristic)을 가상으로 변경했을 때 알고리즘의 의사결정이 동일하게 유지되는지를 평가한다. 순수하게 관측에 기반한 공정성 지표(Observational Fairness Metric)와 달리 이러한 접근 방식은 인과관계(Causal Relationship)와 통계적 상관관계(Statistical Correlation)를 구별하고자 한다. 그 신뢰성은 근본적인 인과적 가정(Causal Assumption)의 타당성과 관련 변수(Relevant Variable)에 대한 충분한 정보의 가용성에 의존한다.

교차적 공정성 측정(Intersectional Fairness Measurement)은 각각의 인구통계학적 특성(Demographic Characteristic)을 독립적으로 분석하는 대신 여러 특성의 조합에 걸쳐 나타나는 격차를 평가한다. 인공지능 시스템은 성별과 연령 범주에서 각각 유사한 성능을 나타내면서도 이러한 속성의 특정 조합에서는 상당한 격차를 발생시킬 수 있다. 교차적 평가(Intersectional Evaluation)는 기존의 집계 기반 공정성 측정(Aggregate Fairness Measurement)이나 단일 속성 공정성 측정(Single-attribute Fairness Measurement)에서 간과될 수 있는 숨겨진 불평등을 발견하는 데 도움이 된다.

공정성 평가(Fairness Evaluation)는 통계적 불확실성(Statistical Uncertainty)을 고려해야 하며, 특히 인구통계학적 하위 집단(Demographic Subgroup)에 상대적으로 적은 수의 관측값이 포함된 경우에는 더욱 중요하다. 신뢰 구간(Confidence Interval), 부트스트랩 추정(Bootstrap Estimation), 유의성 검정(Significance Testing), 효과 크기 분석(Effect Size Analysis)은 관측된 격차가 통계적으로 의미 있고 실질적으로 중요한지를 판단하는 데 도움이 된다. 불충분한 표본 크기(Sample Size)는 불안정한 공정성 추정값(Fairness Estimate)을 생성할 수 있으므로 추가적인 증거 없이 확정적인 결론을 내리는 것은 신뢰하기 어렵다.

공정성 지표(Fairness Metric)는 빈번하게 수학적 비양립성(Mathematical Incompatibility)과 운영적 상충 관계(Operational Trade-off)를 수반한다. 인구통계학적 집단 사이에서 근본적인 결과 발생률(Outcome Rate)이 서로 다르고 예측이 완벽하지 않은 경우, 보정(Calibration), 예측 동등성(Predictive Parity), 오류율 동등성(Error-rate Equality)의 특정 조합은 일반적으로 동시에 달성할 수 없다. 따라서 적절한 공정성 기준(Fairness Criterion)을 선택하기 위해서는 특정 응용 분야에서 어떠한 격차를 우선적으로 고려해야 하는지에 관한 명시적인 윤리적 판단(Ethical Judgment)이 필요하다.

생성형 인공지능(Generative AI)은 기존의 분류 지표(Classification Metric)를 넘어서는 공정성 측정 방법을 요구한다. 이러한 평가에서는 다양한 언어와 인구통계학적 맥락에 걸쳐 고정관념에 기반한 연관성(Stereotypical Association), 표현의 다양성(Representation Diversity), 응답 품질(Response Quality), 응답 거부율(Refusal Rate), 유해성(Toxicity), 문화적 일관성(Cultural Consistency) 등을 분석할 수 있다. 통제된 프롬프트 비교(Controlled Prompt Comparison), 표준화된 벤치마크(Standardized Benchmark), 인간 평가(Human Evaluation)는 생성된 콘텐츠에 존재하는 체계적 격차(Systematic Disparity)를 식별하기 위한 상호 보완적인 메커니즘을 제공한다.

운영 단계의 공정성 측정(Operational Fairness Measurement)은 시스템 배포 이후 인구통계학적 분포(Demographic Distribution), 환경적 조건(Environmental Condition), 사용자 행동(User Behavior), 제도적 관행(Institutional Practice)이 변화할 수 있으므로 지속적인 모니터링(Continuous Monitoring)을 요구한다. 공정성 대시보드(Fairness Dashboard), 하위 집단 성능 보고서(Subgroup Performance Report), 주기적 감사(Periodic Audit), 사전에 정의된 개입 임계값(Predefined Intervention Threshold)은 조직이 새롭게 발생하는 격차를 탐지하는 데 도움이 된다. 또한 공정성 측정은 정적 평가 데이터셋(Static Evaluation Dataset)에서 획득한 예측 결과에만 의존하지 않고 실제 환경의 결과(Real-world Outcome)도 검토해야 한다.

궁극적으로 공정성 측정은 차별(Discrimination)을 식별하고, 편향 완화 전략(Bias Mitigation Strategy)을 평가하며, 책무성 있는 인공지능 시스템(Accountable AI System)을 개발하기 위한 경험적 기반(Empirical Foundation)을 제공한다. 어떠한 단일 지표도 사회 정의(Social Justice)나 형평성 있는 대우(Equitable Treatment)의 복잡성을 완전하게 반영할 수는 없다. 효과적인 공정성 평가는 기술적 성능(Technological Performance)이 정당한 사회적 목표(Legitimate Societal Objective)를 지원하도록 상호 보완적인 통계적 측정(Statistical Measurement), 맥락적 해석(Contextual Interpretation), 인과적 추론(Causal Reasoning), 인간의 감독(Human Oversight)을 통합해야 한다.

## 05.04 Bias Mitigation

![](images/image5.png){width="7.268055555555556in" height="7.268055555555556in"}

편향 완화(Bias Mitigation)는 인공지능 시스템(Artificial Intelligence System)에 존재하는 유해한 편향(Harmful Bias)을 식별하고, 감소시키며, 예방하는 체계적인 과정이다. 주요 목표는 적절한 수준의 예측 정확도(Predictive Accuracy), 신뢰성(Reliability), 운영 효율성(Operational Effectiveness)을 유지하면서 알고리즘 의사결정(Algorithmic Decision-making)의 공정성을 향상시키는 것이다. 효과적인 편향 완화를 위해서는 초기 문제 정의(Problem Formulation)와 데이터 수집(Data Collection)부터 모델 배포(Model Deployment) 및 지속적인 모니터링(Continuous Monitoring)에 이르기까지 인공지능의 전체 생애주기(AI Lifecycle)에 걸친 개입이 필요하다.

편향 완화는 단순히 관측 가능한 통계적 격차(Statistical Disparity)를 수정하는 것이 아니라 불공정성(Unfairness)의 근본적인 원인을 이해하는 것에서 시작된다. 차별적 결과(Discriminatory Outcome)는 역사적 불평등(Historical Inequality), 대표성이 부족한 데이터셋(Unrepresentative Dataset), 부적절한 최적화 목표(Optimization Objective) 또는 제도적 관행(Institutional Practice)에서 비롯될 수 있다. 이러한 인과적 메커니즘(Causal Mechanism)을 식별하면 개발자는 측정 가능한 결과를 단순히 은폐하는 대신 불공정성의 근본적인 원인을 해결하는 편향 완화 전략(Bias Mitigation Strategy)을 선택할 수 있다.

전처리 기법(Preprocessing Technique)은 기계학습 알고리즘(Machine Learning Algorithm)이 적용되기 전에 학습 데이터셋(Training Dataset)에 존재하는 편향을 감소시키는 것을 목표로 한다. 이러한 기법에는 데이터 재표본 추출(Data Resampling), 인스턴스 재가중치 부여(Instance Reweighting), 특성 변환(Feature Transformation), 대표성 있는 데이터 수집(Representative Data Collection) 등이 포함된다. 전처리는 학습 정보의 통계적 특성(Statistical Property)을 변경함으로써 역사적으로 형성된 불이익의 영향을 감소시키고, 모델 개발 과정에서 충분한 고려를 받지 못할 수 있는 인구 집단의 대표성(Representativeness)을 향상시킬 수 있다.

데이터 재표본 추출(Data Resampling)은 과소 대표 집단(Underrepresented Population)의 대표성을 높이거나 과대 대표 집단(Overrepresented Group)의 지배적인 비중을 감소시킴으로써 데이터 불균형(Data Imbalance)을 해결한다. 오버샘플링(Oversampling), 언더샘플링(Undersampling), 합성 데이터 생성(Synthetic Data Generation)은 학습 데이터 분포(Training Distribution)를 조정하기 위한 서로 다른 메커니즘을 제공한다. 그러나 인위적으로 생성된 관측값이 기존의 고정관념(Stereotype)을 재현하거나 인구 집단의 의미 있는 특성을 포착하지 못할 수 있으므로 수치적 균형(Numerical Balance)만으로는 공정성을 보장할 수 없다.

인스턴스 재가중치 부여(Instance Reweighting)는 개별 학습 사례(Training Example)의 인구통계학적 특성(Demographic Characteristic), 결과 분포(Outcome Distribution) 또는 관측된 격차에 대한 기여도에 따라 서로 다른 중요도 값(Importance Value)을 할당한다. 재가중치 부여는 원본 데이터셋(Original Dataset)을 변경하는 대신 각각의 관측값이 학습 과정(Learning Process)에 미치는 영향의 크기를 조정한다. 신중하게 설계된 가중치 전략(Weighting Strategy)은 기존 학습 표본에 포함된 유용한 정보를 보존하면서 하위 집단 성능(Subgroup Performance)을 향상시킬 수 있다.

학습 중 처리 기법(In-processing Technique)은 모델 학습(Model Training) 과정에서 사용되는 학습 알고리즘(Learning Algorithm)과 최적화 절차(Optimization Procedure)에 공정성에 대한 고려사항을 직접 통합한다. 공정성 인식 목적 함수(Fairness-aware Objective Function)는 기존의 예측 손실(Predictive Loss)과 바람직하지 않은 격차에 관련된 추가적인 페널티(Penalty)를 결합한다. 제약 최적화(Constrained Optimization)는 명시적인 공정성 요구사항(Fairness Requirement)을 부과할 수 있으며, 이를 통해 개발자는 예측 성능과 선택된 윤리적·운영적 목표 사이의 균형을 유지할 수 있다.

적대적 편향 제거(Adversarial Debiasing)는 상호 경쟁적인 학습 목표(Competing Learning Objective)를 활용하여 모델 표현(Model Representation)이나 예측 결과가 보호 대상 인구통계학적 속성(Protected Demographic Attribute)에 의존하는 정도를 감소시킨다. 주 모델(Primary Model)은 의도된 예측 작업(Prediction Task)을 수행하도록 학습하는 반면, 적대적 모델(Adversarial Model)은 주 모델의 출력이나 내부 표현(Internal Representation)으로부터 민감한 특성을 추론하고자 한다. 이러한 학습 과정은 주 모델이 유용한 예측 정보를 보존하면서 적대적 모델이 접근할 수 있는 민감한 정보(Sensitive Information)를 제한하도록 유도한다.

공정 표현 학습(Fair Representation Learning)은 작업 관련 정보(Task-relevant Information)를 보존하면서 차별적 의존성(Discriminatory Dependency)을 감소시키는 내부 특성 표현(Internal Feature Representation)을 구축하는 것을 목표로 한다. 정보 이론(Information Theory), 표현 분리(Representation Disentanglement), 인과 모델링(Causal Modeling)에 기반한 기법은 정당한 예측 특성(Legitimate Predictive Characteristic)을 민감한 인구통계학적 정보로부터 분리하는 데 도움이 된다. 그러나 통계적 의존성(Statistical Dependency)을 제거한다고 해서 불공정한 결과가 발생할 수 있는 모든 메커니즘이 자동으로 제거되는 것은 아니다.

후처리 기법(Post-processing Technique)은 이미 학습된 모델(Trained Model)의 내부 매개변수(Internal Parameter)를 반드시 변경하지 않고도 모델이 생성하는 예측이나 의사결정을 수정하는 접근 방식이다. 이러한 접근 방식에는 의사결정 임계값 조정(Decision Threshold Adjustment), 예측 변환(Prediction Transformation), 무작위화된 의사결정 규칙(Randomized Decision Rule) 등이 포함된다. 후처리는 모델 재학습(Model Retraining)에 많은 계산 비용이 필요하거나 기술적으로 재학습이 불가능한 경우 유용할 수 있지만, 근본적인 표현 편향(Representational Bias)과 구조적 한계(Structural Limitation)는 해결되지 않은 상태로 남을 수 있다.

반사실적 및 인과적 편향 완화(Counterfactual and Causal Bias Mitigation) 접근 방식은 보호 대상 특성(Protected Characteristic)이 직접적 또는 간접적인 인과 경로(Causal Pathway)를 통해 예측에 어떠한 영향을 미치는지를 분석한다. 이러한 접근 방식은 정당한 영향(Legitimate Influence)과 잠재적으로 차별적인 메커니즘(Potentially Discriminatory Mechanism)을 구별함으로써 유용한 정보를 무분별하게 제거하지 않으면서 불공정한 의존성을 감소시키는 것을 목표로 한다. 그 효과는 인과 모델(Causal Model)의 타당성, 이용 가능한 증거의 품질, 근본적인 가정(Underlying Assumption)의 정당성에 의존한다.

대규모 언어 모델(Large Language Model, LLM)과 생성형 인공지능(Generative AI)의 편향 완화를 위해서는 사전학습(Pretraining), 지시 튜닝(Instruction Tuning), 선호도 최적화(Preference Optimization), 추론(Inference) 과정 전반에 걸친 개입이 필요하다. 데이터셋 큐레이션(Dataset Curation), 균형 잡힌 다국어 학습(Balanced Multilingual Training), 표적 미세조정(Targeted Fine-tuning), 신중하게 설계된 평가 절차(Evaluation Procedure)는 고정관념에 기반한 연관성(Stereotypical Association)과 불균등한 응답 품질(Unequal Response Quality)을 개선할 수 있다. 그러나 편향 완화 과정에서 정당한 문화적 차이(Cultural Difference), 사실적 정보(Factual Information), 다양한 관점(Diverse Perspective)이 불필요하게 억제되지 않도록 해야 한다.

편향 완화 평가(Bias Mitigation Evaluation)는 상호 보완적인 공정성 지표(Fairness Metric)와 성능 지표(Performance Metric)를 활용하여 개입 이전과 이후의 모델 동작(Model Behavior)을 비교하는 과정을 요구한다. 인구통계학적 동등성(Demographic Parity), 기회 균등(Equal Opportunity), 균등화된 오즈(Equalized Odds), 예측 동등성(Predictive Parity), 교차적 평가(Intersectional Evaluation)는 편향 완화의 효과를 평가하기 위한 서로 다른 관점을 제공한다. 관측된 개선이 실질적으로 의미 있는지를 판단하기 위해서는 통계적 불확실성(Statistical Uncertainty), 하위 집단의 표본 크기(Subgroup Sample Size), 응용 분야별 결과(Application-specific Consequence)도 함께 고려해야 한다.

공정성 개입(Fairness Intervention)은 충분한 맥락적 이해(Contextual Understanding) 없이 적용될 경우 비의도적 결과(Unintended Consequence)를 초래할 수 있다. 하나의 공정성 지표를 개선하면 다른 지표가 악화될 수 있으며, 지나치게 강한 제약조건(Constraint)은 예측 신뢰성(Predictive Reliability)을 저하시키거나 이전에는 영향을 받지 않았던 인구 집단에 불이익을 줄 수 있다. 따라서 책임 있는 편향 완화(Responsible Bias Mitigation)는 벤치마크 개선(Benchmark Improvement)에만 의존하지 않고 상충 관계(Trade-off)를 분석하며, 설계 결정(Design Decision)을 문서화하고, 현실적인 운영 시나리오(Operational Scenario)를 기반으로 개입의 효과를 검증해야 한다.

인간의 감독(Human Oversight)과 제도적 책무성(Institutional Accountability)은 효과적인 편향 완화를 구성하는 필수적인 요소이다. 조직은 이의가 제기된 의사결정(Contested Decision)을 검토하고, 차별적 결과를 조사하며, 부적절한 시스템 동작을 수정하고, 실질적인 이의 제기 기회(Opportunity for Appeal)를 제공하기 위한 절차를 수립해야 한다. 지속적인 모니터링(Continuous Monitoring)과 주기적인 재평가(Periodic Reassessment)는 인구 집단, 운영 환경(Operational Environment), 사회적 기대(Social Expectation)가 변화함에 따라 편향 완화 전략이 지속적으로 효과를 유지하도록 지원한다.

궁극적으로 편향 완화는 일회성 기술적 수정(Technical Correction)이 아니라 데이터 엔지니어링(Data Engineering), 기계학습(Machine Learning), 윤리적 추론(Ethical Reasoning), 제도적 거버넌스(Institutional Governance)를 통합하는 지속적인 사회기술적 과정(Sociotechnical Process)이다. 모든 형태의 편향을 완전하게 제거하는 것은 기술적으로 실현 가능하지 않을 수 있으며, 개념적으로도 반드시 의미 있는 것은 아니다. 편향 완화의 근본적인 목표는 부당한 격차(Unjust Disparity)를 감소시키고, 차별적 결과(Discriminatory Consequence)를 예방하며, 인공지능이 형평성 있는 기회(Equitable Opportunity)와 지속 가능한 인간 발전(Sustainable Human Development)에 기여하도록 보장하는 것이다.

## 05.05 Fair AI Systems

![](images/image6.png){width="7.268055555555556in" height="7.268055555555556in"}

공정한 인공지능 시스템(Fair AI System)은 인간의 존엄성(Human Dignity)을 존중하고, 형평성 있는 대우(Equitable Treatment)를 증진하며, 부당한 차별(Unjust Discrimination)을 최소화하는 방식으로 작동하도록 설계된 지능형 시스템(Intelligent System)이다. 이러한 시스템의 개발은 기술적인 편향 제거(Bias Elimination)를 넘어 윤리적 원칙(Ethical Principle), 조직적 책임(Organizational Responsibility), 사회적 기대(Societal Expectation)를 포괄한다. 따라서 공정성(Fairness)은 시스템 배포 이후에 도입되는 선택적인 개선사항이 아니라 근본적인 시스템 요구사항(System Requirement)으로 취급되어야 한다.

설계 기반 공정성(Fairness by Design)은 인공지능 시스템 개발의 초기 단계부터 공정성에 대한 고려사항을 확립하는 접근 방식이다. 문제 정의(Problem Formulation), 이해관계자 식별(Stakeholder Identification), 요구사항 공학(Requirements Engineering), 위험 평가(Risk Assessment)는 잠재적인 혜택과 피해의 분배를 명시적으로 고려해야 한다. 초기 단계부터 시스템 아키텍처(System Architecture)에 공정성을 통합하면 사후 교정 개입(Corrective Intervention)에 대한 의존도를 감소시키고, 차별적 메커니즘(Discriminatory Mechanism)이 운영 절차(Operational Process)에 깊이 내재되는 것을 방지할 수 있다.

공정한 인공지능 시스템은 의도된 응용 분야(Intended Application)와 사회적 맥락(Social Context)을 반영하는 명확하게 정의된 공정성 목표(Fairness Objective)를 요구한다. 이러한 목표는 윤리적 원칙을 측정 가능한 기술적 요구사항(Technical Requirement), 운영 제약조건(Operational Constraint), 조직적 책임으로 변환해야 한다. 서로 다른 공정성 기준(Fairness Criterion)이 상충할 수 있으므로 개발자는 자동화된 의사결정(Automated Decision-making)이 영향을 받는 개인과 공동체에 미치는 결과를 반영하여 정당한 우선순위(Justified Priority)를 설정해야 한다.

책임 있는 데이터 거버넌스(Responsible Data Governance)는 공정한 인공지능을 위한 필수적인 기반을 제공한다. 학습 데이터셋(Training Dataset)은 대표성(Representativeness), 역사적 편향(Historical Bias), 측정 정확도(Measurement Accuracy), 주석 일관성(Annotation Consistency), 모집단 포괄 범위(Population Coverage)에 대해 평가되어야 한다. 데이터의 출처 및 이력(Data Provenance), 수집 방법론(Collection Methodology), 알려진 한계(Known Limitation)에 대한 투명한 문서화(Transparent Documentation)는 개발자와 감사 담당자가 정보가 모델 동작(Model Behavior)에 어떠한 영향을 미치는지를 이해하고 잠재적인 불공정성의 원인을 식별할 수 있도록 지원한다.

공정한 모델 개발(Fair Model Development)은 적절한 아키텍처 선택(Architectural Choice), 공정성 인식 학습 목표(Fairness-aware Learning Objective), 편향 완화 기법(Bias Mitigation Technique)을 기계학습 파이프라인(Machine Learning Pipeline)에 통합한다. 전처리(Preprocessing), 학습 중 처리(In-processing), 후처리(Post-processing) 방법은 차별적 결과(Discriminatory Outcome)를 감소시키기 위한 상호 보완적인 메커니즘을 제공한다. 이러한 방법의 선택은 편향의 근본적인 원인, 계산 요구사항(Computational Requirement), 규제 의무(Regulatory Obligation), 의도된 운영 환경(Operational Environment)에 따라 이루어져야 한다.

공정성 평가(Fairness Evaluation)는 전체적인 예측 성능(Aggregate Predictive Performance)을 넘어 다양한 인구 집단에 걸쳐 오류, 기회 및 위험이 어떠한 방식으로 분배되는지를 분석해야 한다. 인구통계학적 동등성(Demographic Parity), 기회 균등(Equal Opportunity), 균등화된 오즈(Equalized Odds), 예측 동등성(Predictive Parity), 교차적 공정성 측정(Intersectional Fairness Measurement)은 상호 보완적인 평가 관점을 제공한다. 이러한 측정 방법을 맥락적 분석(Contextual Analysis)과 결합하면 개별적인 통계 지표(Statistical Indicator)에만 의존하여 잘못된 결론을 도출하는 것을 방지할 수 있다.

투명성(Transparency)과 설명 가능성(Explainability)은 영향을 받는 개인, 개발자 및 독립적인 감사 담당자가 자동화된 의사결정에 영향을 미치는 요소를 이해할 수 있도록 함으로써 공정한 인공지능 시스템을 지원한다. 모델 카드(Model Card), 데이터셋 문서화(Dataset Documentation), 의사결정 설명(Decision Explanation), 시스템 수준의 정보 공개(System-level Disclosure)는 제도적 책무성(Institutional Accountability)을 향상시킬 수 있다. 그러나 투명성은 효과적인 평가(Effective Evaluation), 교정 메커니즘(Corrective Mechanism), 실질적인 검토 기회(Opportunity for Review)가 수반되지 않는 한 그 자체만으로 공정성을 확립할 수 없다.

인간의 감독(Human Oversight)은 중대한 결과를 초래할 수 있는 인공지능 의사결정이 적절한 인간의 판단(Human Judgment)과 제도적 책임(Institutional Responsibility)의 적용을 받도록 보장한다. 자동화된 의사결정의 영향을 받는 개인은 이해할 수 있는 설명(Understandable Explanation), 정정 절차(Correction Procedure), 실질적인 이의 제기 메커니즘(Appeal Mechanism)에 접근할 수 있어야 한다. 인간 검토자(Human Reviewer) 역시 알고리즘의 한계(Algorithmic Limitation)를 인식하고, 차별적인 시스템 동작을 강화할 수 있는 자동화 편향(Automation Bias)을 방지하기 위한 충분한 교육을 받아야 한다.

포용적인 이해관계자 참여(Inclusive Stakeholder Participation)는 자동화 시스템의 영향을 받는 인구 집단의 경험과 관점을 반영함으로써 공정한 인공지능 개발(Fair AI Development)을 강화한다. 엔지니어(Engineer), 분야별 전문가(Domain Specialist), 정책 입안자(Policymaker), 윤리학자(Ethicist), 공동체 대표(Community Representative)는 서로 다른 형태의 지식을 제공한다. 실질적인 참여(Meaningful Participation)는 간과된 위험을 식별하고, 부적절한 가정에 의문을 제기하며, 실제 사회적 요구(Social Need)를 반영하는 공정성 요구사항(Fairness Requirement)을 수립하는 데 도움이 된다.

공정성은 지속적인 모니터링(Continuous Monitoring), 주기적인 평가(Periodic Evaluation), 통제된 시스템 업데이트(Controlled System Update)를 통해 배포 과정 전반에 걸쳐 유지되어야 한다. 인구통계학적 분포(Demographic Distribution), 사용자 행동(User Behavior), 환경적 조건(Environmental Condition), 제도적 관행(Institutional Practice)의 변화는 모델이 초기 공정성 요구사항을 충족하더라도 새로운 격차를 발생시킬 수 있다. 따라서 운영 모니터링(Operational Monitoring)에는 하위 집단 성능 지표(Subgroup Performance Indicator), 사고 보고(Incident Reporting), 사전에 정의된 교정 절차(Predefined Corrective Procedure)가 포함되어야 한다.

독립적 감사(Independent Auditing)와 제도적 거버넌스(Institutional Governance)는 인공지능 시스템이 확립된 공정성 약속(Fairness Commitment)을 충족하는지를 검증하기 위한 메커니즘을 제공한다. 조직은 개발 의사결정(Development Decision), 평가 결과(Evaluation Result), 편향 완화 개입(Mitigation Intervention), 운영상 사고(Operational Incident)에 대한 추적 가능한 기록(Traceable Record)을 유지해야 한다. 명확하게 할당된 책임(Clearly Assigned Responsibility)과 독립적인 검토 절차(Independent Review Process)는 공정성 요구사항이 단순히 이상적인 윤리적 선언(Ethical Statement)에 머무르지 않고 실질적인 집행력을 유지하도록 지원한다.

공정한 인공지능 시스템은 공정성과 개인정보 보호(Privacy), 보안(Security), 강건성(Robustness), 신뢰성(Reliability), 예측 정확도(Predictive Accuracy)를 포함한 다른 필수적인 속성 사이의 균형도 유지해야 한다. 민감한 인구통계학적 정보(Sensitive Demographic Information)를 수집하면 공정성 평가를 개선할 수 있지만 개인정보 보호 위험(Privacy Risk)이 발생할 수 있다. 마찬가지로 공정성 제약조건(Fairness Constraint)은 모델 성능(Model Performance)이나 운영 효율성(Operational Efficiency)에 영향을 미칠 수 있다. 책임 있는 시스템 공학(Responsible System Engineering)은 공정성을 희생 가능한 요소로 취급하지 않으면서 이러한 상충 관계(Trade-off)를 투명하게 평가해야 한다.

기반 모델(Foundation Model)과 생성형 인공지능(Generative AI)은 하나의 모델이 다양한 언어, 문화 및 제도적 환경에 걸쳐 수많은 응용 분야를 지원할 수 있으므로 추가적인 공정성 문제(Fairness Challenge)를 발생시킨다. 공정성 평가에서는 표현 품질(Representation Quality), 고정관념에 기반한 연관성(Stereotypical Association), 응답 일관성(Response Consistency), 접근성(Accessibility), 불균등한 응답 거부 행동(Unequal Refusal Behavior)을 검토해야 한다. 범용 모델 평가(General-purpose Model Evaluation)만으로는 모든 응용 분야에서 공정성을 보장할 수 없으므로 하위 응용 분야 적응(Downstream Adaptation)과 배포 통제(Deployment Control)가 여전히 필요하다.

공정성은 인공지능 기술과 그에 수반되는 경제적·사회적 혜택에 대한 형평성 있는 접근(Equitable Access)도 포괄한다. 계산 자원(Computational Resource), 디지털 인프라(Digital Infrastructure), 언어 지원(Language Support), 접근성(Accessibility), 교육 기회(Educational Opportunity)의 차이는 개별 알고리즘이 통계적 공정성 기준(Statistical Fairness Criterion)을 충족하더라도 상당한 불평등을 발생시킬 수 있다. 따라서 공정한 인공지능 개발은 지능형 시스템의 동작뿐만 아니라 기술적 역량(Technological Capability)이 사회 전반에 걸쳐 어떻게 분배되는지도 고려해야 한다.

인공지능이 핵심 인프라(Critical Infrastructure)와 제도적 의사결정(Institutional Decision-making)에 점점 더 깊이 통합됨에 따라 공정성은 신뢰할 수 있는 기술 문명(Trustworthy Technological Civilization)을 규정하는 핵심적인 특성이 될 것이다. 고도화된 자율 시스템(Advanced Autonomous System)은 점차 복잡해지는 상호작용(Interaction)과 변화하는 환경에서도 형평성 있는 대우를 유지해야 한다. 이러한 목표를 달성하기 위해서는 확장 가능한 감독(Scalable Oversight), 적응형 거버넌스(Adaptive Governance), 국제적 협력(International Cooperation), 지속적인 공적 책무성(Public Accountability)이 필요하다.

궁극적으로 공정한 인공지능 시스템은 공정성의 기반(Fairness Foundations), 데이터 편향 분석(Data Bias Analysis), 알고리즘 편향 식별(Algorithmic Bias Identification), 공정성 측정(Fairness Measurement), 편향 완화(Bias Mitigation)를 하나의 통합된 공학 및 거버넌스 프레임워크(Engineering and Governance Framework)로 결합한 결과이다. 이러한 시스템의 목적은 모든 상황에서 동일한 결과(Identical Outcome)를 보장하는 것이 아니라 부당한 불이익(Unjust Disadvantage)을 방지하고 정당한 기회(Legitimate Opportunity)를 증진하는 것이다. 장기적인 목표는 인공지능이 사회 정의(Social Justice), 인간의 자율성(Human Autonomy), 포용적인 문명 발전(Inclusive Civilizational Development)을 강화하도록 보장하는 것이다.
