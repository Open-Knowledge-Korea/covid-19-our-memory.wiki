# [정부 정책 및 대응 데이터](https://github.com/Open-Knowledge-Korea/covid-19-our-memory/tree/master/data/mainevent)

* yong27/coronadaily의 코로나19 감염현황 데이터 일일분석(~6.19)을 기반으로 7.23까지를 추가적으로 수집하여 '<a href="https://github.com/Open-Knowledge-Korea/covid-19-our-memory/blob/master/data/mainevent/%EC%9D%BC%EA%B0%84%EC%8B%9C%EB%8F%84%EB%B3%84%ED%99%95%EC%A7%84%EC%9E%90%EC%88%98.xlsx">일간시도별 확진자수</a>'를 마련하였다. 
* 해당 데이터를 기반으로 확진자 수, 격리해제 수 데이터를 가공하여 각각 ‘<a href = "https://github.com/Open-Knowledge-Korea/covid-19-our-memory/blob/master/data/mainevent/%EB%88%84%EC%A0%81%20%ED%99%95%EC%A7%84%EC%9E%90%20%EC%88%98.xlsx">누적 확진자 수.xlsx</a>’, ‘<a href = "https://github.com/Open-Knowledge-Korea/covid-19-our-memory/blob/master/data/mainevent/1-2)%20%EB%88%84%EC%A0%81%20%ED%99%95%EC%A7%84%EC%9E%90%20%EC%B6%94%EC%9D%B4%20%26%202-1)%20%EC%A7%80%EC%97%AD%EB%B3%84%20%EB%88%84%EC%A0%81%20%ED%99%95%EC%A7%84%EC%9E%90%20%EC%88%98.xlsx">1-2) 누적 확진자 추이 & 2-1) 지역별 누적 확진자 수.xlsx</a>’, ‘<a href ="https://github.com/Open-Knowledge-Korea/covid-19-our-memory/blob/master/data/mainevent/%EB%8D%B0%EC%9D%B4%ED%84%B0%EC%85%8B1.xlsx">데이터셋1.xlsx</a>, <a href ="https://github.com/Open-Knowledge-Korea/covid-19-our-memory/blob/master/data/mainevent/%EB%8D%B0%EC%9D%B4%ED%84%B0%EC%85%8B2.xlsx">데이터셋2.xlsx</a>’ 를 만들었다.
* ‘dataset.xlsx’은 해외유입과 지역 발생 수 데이터를 가공하여 분석에 활용했다.

# [사회 데이터](https://github.com/Open-Knowledge-Korea/covid-19-our-memory/tree/master/data/society)

* **article-crawling** : 사회 관련 기사를 수집하고, 각 html 크롤링한 데이터

* **blue-house-petition-analysis** :
	* 청와대 청원 홈페이지에서 ‘코로나’,’코비드’,’corona’,’covid19’,’covid’,’우한폐렴’를 검색하여 크롤링함. 청원일시, 청원내용, 동의한사람 수 등의 데이터가 들어있음.

* **confirmed-data-per-region** :
	* 경기도, 대구, 부산, 서울, 세종, 전북의 확진자 경로 현황 데이터. 각 시청, 도청의 데이터를 크롤링함.
	* 확진자수 데이터 : 시군구별의 세분화된 확진자 정보는 각 구청 홈페이지에 들어가 직접 계수하여 엑셀로 만듦. 엑셀에 각 구청 URL 첨부. 해외유입 포함과 해외유입 제외된 데이터 존재.

* **etc** : 
	* 고용 : 2020.01-2020.06 고용 현황(연령별, 교육정도, 산업별)
	* 노동 : 성별-연령별 경제활동인구 데이터(2019.04-2020.04)와, 성별-직업별 취업자 데이터(2019.11-2020.04)가 있음.
	* 범죄 : 사이버 범죄, 관서별 청소년 5대 범죄 현황, 아동학대 신고접수 이미지 등의 데이터가 있음. 하지만, 대부분 2019년도의 데이터이기 때문에 코로나 관련 분석엔 부적합.
	* 언론 : 이태원 사건이후 동성애자 혐오 관련 언론보도에 대한 데이터. 빅카인즈에서 ‘게이클럽’, ‘성소수자’, ‘이태원’ 검색한 데이터.
	* 이혼율 : 2019-2020.3까지의 인구동향(출생, 사망, 혼인, 이혼) 데이터.
	* 자살율 : 2020-2020.3까지의 사망원인(고의적 자해) 데이터




* **취약계층 회귀 분석** :
	* 시각화 : 혜식님코드 이용한 전국 시군구별 시각화 코드와 결과 엑셀 파일.
	* 원데이터 : 
		* 지역별 산업체 원데이터: 행정구역(시군구)별로 총사업체수, 총종사자수, 성별 등의 지역구별 산업체 데이터.
		인구 가구 및 주택 읍면동, 시군구 : 인구 데이터. (2015,2016기준)
		* 1차 가공 코드 및 데이터:
			* 전체 산업체별 데이터 전처리 : 원데이터/지역별 산업체 원데이터 파일을 임의로 조작하기 위한 데이터 전처리 코드. ipynb형식 
			* 대분류 산업별 데이터 : 임의의 전처리를 통해 행정구역-산업체대분류 데이터를 나누었음.
			* 소분류 산업별 데이터 : 임의의 전처리를 통해 행정구역-산업체 대분류안에 있는 소분류 산업별 데이터를 나누었음.


	* 최종 산업별 분석 코드 및 데이터 : 
		* 확진자 인구 산업별 데이터 merge.ipynb : 시군구별 확진자수와 인구대비 산업체수, 인구대비 종사자수, 총 산업체수 등의 데이터를 취합하기 위한 코드.
		* 최종 대분류 산업별 데이터 : 취합한 데이터를 산업체 대분류로 나눈 데이터.
		* 최종 소분류 산업별 데이터 : 취합한 데이터를 산업체 소분류로 나눈 데이터.
		* 상관계수 이측정 코드 : 시군구별로 인구대비 산업체 종사자수와 확진자수의 상관관계, 인구대비 산업체수와 확진자수의 상관관계 등을 알아보기 위한 ipynb 코드와, 그 결과인 csv파일 있음.
			
	
# [경제 데이터](https://github.com/Open-Knowledge-Korea/covid-19-our-memory/tree/master/data/economy)

* 고용동향:
 	* 데이터: [통계청 고용동향 6월](https://github.com/Open-Knowledge-Korea/covid-19-our-memory/blob/master/data/economy/%EA%B3%A0%EC%9A%A9%EB%8F%99%ED%96%A5/ssec2006.xls)

	* 전체: 고용동향(1월-6월)에서 전체 취업자 수, 고용률, 실업자 수, 실업률 수치, 일시휴직자, 확산실업률을 정리해 시각화한 자료

	* 산업별: 고용동향(1월-6월)에서 산업별 취업자 증감률을 정리해 시각화한 자료


* 업종별 동향(매출 소비):

 	* 데이터: [(보도자료)2020년 14분기_가계동향조사 결과](https://github.com/Open-Knowledge-Korea/covid-19-our-memory/blob/master/data/economy/%EC%97%85%EC%A2%85%EB%B3%84_%EB%8F%99%ED%96%A5/%EC%86%8C%EB%B9%84/(%EB%B3%B4%EB%8F%84%EC%9E%90%EB%A3%8C)2020%EB%85%84_14%EB%B6%84%EA%B8%B0_%EA%B0%80%EA%B3%84%EB%8F%99%ED%96%A5%EC%A1%B0%EC%82%AC_%EA%B2%B0%EA%B3%BC.hwp)
	* 전체: 소득부문과 지출부문을 통합 및 개편한 조사 내용으로, 가계의 소득 및 지출 통계와 소득과 지출을 연계한 가계수지 지표(평균소비 성향, 흑자율 등)를 분석한 결과
	* 업종별: 업종별 가구당 월평균 소비지출 중 전년동월대비 증감률이 얼마나 늘었고, 줄었는지를 중점적으로 분석


 	* 데이터: [2020년 3월 및 1분기 온라인쇼핑 동향](https://github.com/Open-Knowledge-Korea/covid-19-our-memory/blob/master/data/economy/%EC%97%85%EC%A2%85%EB%B3%84_%EB%8F%99%ED%96%A5/%EC%86%8C%EB%B9%84/2020%EB%85%84_3%EC%9B%94_%EB%B0%8F_1%EB%B6%84%EA%B8%B0_%EC%98%A8%EB%9D%BC%EC%9D%B8%EC%87%BC%ED%95%91%20%EB%8F%99%ED%96%A5.pdf)
	* 전체: ‘PC기반 인터넷 쇼핑 거래액’과 ‘모바일기반 인터넷쇼핑 거래액’을 포괄한 다양한 상품군의 기간별 합계, 구성비, 증감률을 보여주는 자료이다.
	* 상품군별: 상품군별 온라인 쇼핑거래액의 전년동월비 증감률을 중점적으로 분석


 	* 데이터: [소비자동향조사_전국](https://github.com/Open-Knowledge-Korea/covid-19-our-memory/blob/master/data/economy/%EC%97%85%EC%A2%85%EB%B3%84_%EB%8F%99%ED%96%A5/%EC%86%8C%EB%B9%84/%EC%86%8C%EB%B9%84%EC%9E%90%EB%8F%99%ED%96%A5%EC%A1%B0%EC%82%AC_%EC%A0%84%EA%B5%AD__20200717214025.csv)
	* 전체: 사람들의 분야 및 기간별 소비동향을 나타내는 지표이며 성별, 소득, 지역, 업종 등 다양한 기준을 통해 많은 유의미한 소비동향 데이터를 제공해준다.
	* 업종별: 의료 및 보건비, 교육비 지출전망 CSI를 중점적으로 분석


* 동학개미운동:
	* 데이터: [한국거래소](http://www.krx.co.kr/main/main.jsp) 데이터

	* 전체: 

        * [imf(외환위기) 시기 KOSPI지수](https://github.com/Open-Knowledge-Korea/covid-19-our-memory/blob/master/data/economy/%EB%8F%99%ED%95%99%EA%B0%9C%EB%AF%B8%EC%9A%B4%EB%8F%99/97.08.01_98.07.31kospi.csv): matplotlib으로 시각화 하여

        * [2020.1.2~7.20.KOSPI지수](https://github.com/Open-Knowledge-Korea/covid-19-our-memory/blob/master/data/economy/%EB%8F%99%ED%95%99%EA%B0%9C%EB%AF%B8%EC%9A%B4%EB%8F%99/kospi%EC%A7%80%EC%88%98.csv)

        * [2020년 투자자별 KOSPI 실적](https://github.com/Open-Knowledge-Korea/covid-19-our-memory/blob/master/data/economy/%EB%8F%99%ED%95%99%EA%B0%9C%EB%AF%B8%EC%9A%B4%EB%8F%99/kospi%ED%88%AC%EC%9E%90%EC%9E%90%EB%B3%84%20%EC%8B%A4%EC%A0%81%EA%B7%B8%EB%9E%98%ED%94%84.xls)

        * [외국인kospi보유량추이](https://github.com/Open-Knowledge-Korea/covid-19-our-memory/blob/master/data/economy/%EB%8F%99%ED%95%99%EA%B0%9C%EB%AF%B8%EC%9A%B4%EB%8F%99/%EC%99%B8%EA%B5%AD%EC%9D%B8kospi%EB%B3%B4%EC%9C%A0%EB%9F%89%EC%B6%94%EC%9D%B4.csv)


# [환경 데이터 ](https://github.com/Open-Knowledge-Korea/covid-19-our-memory/tree/master/data/environment)
* **국내 미세먼지 통계**:
     * 가공 data: 미세먼지 각 시도 수치를 전체 시도의 평균으로 수치냄. 
     * airKorea raw data/KOSIS raw data: 2019년 11월 이전의 자료는 KOSIS에서 사용. 

* **국내 교통량 통계**:
     * 가공 data: ['한국 도로공사 공공데이터 포털'](http://data.ex.co.kr/visual/allrange)에 있는 전구간 교통량 (캘린더형) 수치에 따른 값임. 
                  '전구간'은 국내 고속도로 및 민자 고속도로 중 한국 도로공사와 정보를 공유하는 도로에 한정함. 
                  위 사이트의 dataset>전국 교통량 의 csv data와 캘린더형의 데이터가 대부분 일치 했으나, 2018/11/29-30, 2018/12/28-31, 2019/1/31, 2/26-28, 
                  3/28-31, 4/29-30, 5/30-31, 6/28-30, 2020/1/31, 2/27-29, 3/31, 4/27-30, 5/29-31, 6/29-30 의 총 35개의 데이터가 일치하지 않았음.
                  (캘린더형 표에서 각 값에 마우스 올리면 정확한 수치 확인 가능)
                  csv data의 일부 값들이 누락되어 발생한 불일치로 판단하여, 캘린더형을 기준으로 분석함.
     * 한국도로공사 raw data: 월별 '전국 교통량'자료를 다운 받은 뒤, 입출구 코드의 출구 코드 '1'에 해당하는 값만 더해야 캘린더형의 수치와 일치한 값을 구할 수 있음. 


* **국내 석유 소비량**:
     * 가공 data: 대한 석유협회에서 사진 파일로 제공하는 값 중 석유, 경유, 나프타의 값만 수치로 정리함. 
                  전년 동월 대비 비교 가능하나, 월 갱신 될 때 마다 전년 데이터 사라짐. 
     * 대한 석유 협회 pdf: xlsx나 csv 파일 없음. 

* **국내 항공량 통계**:
     * 가공 data: 공항별 전년 대비 통계 중 운항(편수)에 대한 데이터만 정리함. (여객(명), 화물(ton)에 대한 자료도 있음.)
     * 한국 항공 공사 raw data: 국내 15개 공항별로 월별 자료, 동월 전년 대비 자료 구할 수 있음. (2018~2020 특정 자료만 다운)

* **수원시 재활용 처리 통계**:
     * 가공 data: '수원도시공사 자원 순환센터' 월별 재활용품 반입량 분석. (반출량과 대형폐기물, 가로모래에 대한 통계도 있음.)
     * 수원시 raw data: 이미지 파일 xlsx로 변환. 

* **온실가스 처리 통계**
     * 가공 data: '국가 온실가스 배출 추이' 연도별 데이터(1990~2017)년 분석. 총배출량만 분석하였음, 'Energy related CO2 emissions, 1990-2019'

# [교육 데이터](https://github.com/Open-Knowledge-Korea/covid-19-our-memory/tree/master/data/education)

* [**등교수업 현황**](https://github.com/Open-Knowledge-Korea/covid-19-our-memory/tree/master/data/education/go%20to%20school)
    
     * 등교수업 조정현황 데이터:

          * 원데이터: [교육부-보도자료-등교수업현황자료](https://www.moe.go.kr/boardCnts/list.do?boardID=294&m=020402&s=moe) 

          * 교육부에서 공개한 등교수업현황자료를 수집 후, 등교수업 조정현황 데이터 추출하여 xlsx형식으로 구축했다.

     * 날짜별 지역별 등교수업 조정현황 데이터:

          * 교육부에서 공개한 등교수업현황자료를 수집 후, xlsx형식 구축했고 이후 한 파일에 날짜별로 추합하여 날짜별 등교수업 조정현황 데이터를 구축했다.
       

     * 날짜별 시군구별 등교수업 조정 현황 데이터:

          * 기존의 날짜별 등교수업 조정현황 데이터를 지역구분을 시,군,구로 세분화하여 데이터 구축 

* [**코로나 19 지역 확진현황**](https://github.com/Open-Knowledge-Korea/covid-19-our-memory/tree/master/data/education/local%20infection)

     * 날짜별 지역 확진현황 데이터:
          * 원데이터 : [질병 관리본부-보도자료의 코로나바이러스감염증-19 국내 발생 현황](https://www.cdc.go.kr/board/board.es?mid=a20501000000&bid=0015)

          * 질병관리본부에서 공개한 데이터를 수집, 날짜를 기준으로 추합하여 데이터 구축

# [문화 데이터](https://github.com/Open-Knowledge-Korea/covid-19-our-memory/tree/master/data/culture)

* **기타 폴더**

한국온라인광고협회: 2020년 디지털미디어트렌드 보고서로, 참고하였다.

* **영화산업 데이터**

영화관입장권통합전산망(KOBIS): 2019년 총 관객수 및 매출액(월별), 2020년 총 관객수 및 매출액(월별). 분석에 사용한 데이터는 7월 23일까지의 집계를 포함한다.

* **공연예술 데이터**

공연예술통합전산망(KOPIS): 2019년 기간별 공연통계, 2020년 기간별 공연통계. 분석에 사용한 데이터는 7월 22일까지의 집계를 포함한다.

공연예술종합 월별 예약 수, 매출액: html 파일로, 월별로 나뉘어져 있기 때문에, 합쳐진 데이터를 확보하여 사용하지 않았음.

* **정책**

문화체육관광부: 문화체육관광부의 보도자료에서 가져온 데이터.

* **서울공공도서관**

서울 24개 구의 공공도서관 대출 현황 데이터로 요청하여 수집한 자료이다. 여기서 총 5개의 자료를 데이터를 분석에 사용했다.

* **관광-항공**

월별 수입, 지출: 관광 수입 및 지출의 수치 및 증감률 시각화, 한국관광공사 홈페이지 관광 통계에서 관광 수입 및 지출 통계 데이터 활용

항공: 공항별 전년대비 운항(편수)와 승객(명)의 증감률(양양 제외), 한국공항공사 홈페이지 공항별 전년대비 통계 데이터 활용.

관광사업체: 관광지식정보시스템의 자료이다. 분석에서는 사용하지 않았지만 참고하였다.

주요국가: 전년대비 방한 외래 관광객 수와 국민 해외 관광객 수 성장률 시각화, 한국관광공사 홈페이지 관광 통계에서 주요국가통계 데이터 활용

월별 통계보고: 한국관광공사의 통계월보로 올해 1월부터 5월까지의 데이터를 보관해놨다. 분석에서 직접 사용하지는 않았다.

전체 국가: 입국 및 출국에 관한 시각화, 한국관광공사 홈페이지의 관광 통계 부분에 나와있는 전체국가통계 데이터 활용

* **OTT**

OTT 관련 기사 데이터와 자료 링크 몇 가지 정리해 놓은 것.
한국방송콘텐츠진흥원의 ‘코로나19 시대의 방송영상산업’: 참고한 자료.

* **문화 events**

자료 수집에 참고한 기사, 사이트 등을 모아놓은 자료.
