
# 로또 당첨 판매점 가져오기 (Crawling)


```python
#로또 당첨판매점 조회 페이지에서 정보 가져오기
def getLottoStorePage(lottoRound, page):
    urlString = 'https://www.dhlottery.co.kr/store.do?method=topStore&pageGubun=L645&drwNo={lottoRound}&nowPage={page}'
    urlString = urlString.format(lottoRound=lottoRound,page=page)
    html = urlopen(urlString)
    bsObject = BeautifulSoup(html, "html.parser")
    return bsObject

#table tbody 영역을 pandas로 변환
def getTableData(tbodyObject, place):
    table = []
    if(not tbodyObject.find('tr','nodata')):
        for tr in tbodyObject.findAll('tr'):
            row = [place];   
            for td in tr.findAll('td'):
                if(td.string):
                    row.append(td.string.strip())
            if(len(row) == 4):
                row.insert(2,'')
            table.append(row);
    
    df = pd.DataFrame(table,columns=['place', 'index','storeName','selection','storeAddress'])
    return df;

#2등 페이지의 max를 가져옴
def getSecondPlaceMaxPage(bsObject):
    pages = bsObject.body.find("div","paginate_common")
    return int(pages.findAll('a')[-1].string) if pages else 0
    
```


```python
from urllib.request import urlopen
from bs4 import BeautifulSoup
import pandas as pd


lottoRound = 1040
bsObject = getLottoStorePage(lottoRound,1)

tableObject= bsObject.body.find("table","tbl_data tbl_data_col")
tbodyObject = tableObject.find("tbody")

# 1등 가져오기
df = getTableData(tbodyObject,'1')

# 2등 가져오기
secondPlaceMaxPage = getSecondPlaceMaxPage(bsObject)
for page in range(1,secondPlaceMaxPage+1):
    bsObject = getLottoStorePage(lottoRound,page)
    tbo= bsObject.body.findAll("table","tbl_data tbl_data_col")[1].find("tbody")
    df = pd.concat([df, getTableData(tbo,'2')],ignore_index=True)
    
    
```


```python
df




    

```




<div>

<table border="1" class="dataframe">
  <thead>
    <tr style="text-align: right;">
      <th></th>
      <th>place</th>
      <th>index</th>
      <th>storeName</th>
      <th>selection</th>
      <th>storeAddress</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <th>0</th>
      <td>1</td>
      <td>1</td>
      <td>소리창고</td>
      <td>수동</td>
      <td>서울 강서구 강서로 306</td>
    </tr>
    <tr>
      <th>1</th>
      <td>1</td>
      <td>2</td>
      <td>로그인편의점</td>
      <td>수동</td>
      <td>서울 성동구 천호대로 430 103호 로그인편의점</td>
    </tr>
    <tr>
      <th>2</th>
      <td>1</td>
      <td>3</td>
      <td>뉴빅마트</td>
      <td>자동</td>
      <td>부산 기장군 정관중앙로 48 106호</td>
    </tr>
    <tr>
      <th>3</th>
      <td>1</td>
      <td>4</td>
      <td>새상무복권</td>
      <td>자동</td>
      <td>광주 서구 치평로 30 수암빌딩 1층 102호</td>
    </tr>
    <tr>
      <th>4</th>
      <td>1</td>
      <td>5</td>
      <td>온천로또방</td>
      <td>자동</td>
      <td>대전 유성구 계룡로 92 유성CJ나인파크 1층 101-3호</td>
    </tr>
    <tr>
      <th>5</th>
      <td>1</td>
      <td>6</td>
      <td>행운복권</td>
      <td>자동</td>
      <td>경기 군포시 대야1로 3 현대팰리스 1동</td>
    </tr>
    <tr>
      <th>6</th>
      <td>1</td>
      <td>7</td>
      <td>드림복권방</td>
      <td>자동</td>
      <td>경기 의정부시 청사로5번길 8-17 1층 112호(신곡동,센타프라자)</td>
    </tr>
    <tr>
      <th>7</th>
      <td>2</td>
      <td>1</td>
      <td></td>
      <td>로또복권대치점</td>
      <td>서울 강남구 개포로 615 석탑프라자1층</td>
    </tr>
    <tr>
      <th>8</th>
      <td>2</td>
      <td>2</td>
      <td></td>
      <td>복권명당</td>
      <td>서울 강북구 삼양로 306</td>
    </tr>
    <tr>
      <th>9</th>
      <td>2</td>
      <td>3</td>
      <td></td>
      <td>안목마트</td>
      <td>서울 강북구 한천로 1024,(번동)</td>
    </tr>
    <tr>
      <th>10</th>
      <td>2</td>
      <td>4</td>
      <td></td>
      <td>자양사거리가로매점</td>
      <td>서울 광진구 자양로 95</td>
    </tr>
    <tr>
      <th>11</th>
      <td>2</td>
      <td>5</td>
      <td></td>
      <td>노다지</td>
      <td>서울 동대문구 한천로 55</td>
    </tr>
    <tr>
      <th>12</th>
      <td>2</td>
      <td>6</td>
      <td></td>
      <td>복권명당</td>
      <td>서울 동작구 국사봉길 26</td>
    </tr>
    <tr>
      <th>13</th>
      <td>2</td>
      <td>7</td>
      <td></td>
      <td>가로매점</td>
      <td>서울 마포구 마포대로 61-1</td>
    </tr>
    <tr>
      <th>14</th>
      <td>2</td>
      <td>8</td>
      <td></td>
      <td>인터넷 복권판매사이트</td>
      <td>동행복권(dhlottery.co.kr)</td>
    </tr>
    <tr>
      <th>15</th>
      <td>2</td>
      <td>9</td>
      <td></td>
      <td>연초2호 쇼케이스7호</td>
      <td>서울 서초구 신반포로 194 강남고속버스터미널 쇼케이스7호</td>
    </tr>
    <tr>
      <th>16</th>
      <td>2</td>
      <td>10</td>
      <td></td>
      <td>인터넷 복권판매사이트</td>
      <td>동행복권(dhlottery.co.kr)</td>
    </tr>
    <tr>
      <th>17</th>
      <td>2</td>
      <td>11</td>
      <td></td>
      <td>노다지복권방</td>
      <td>서울 성동구 성수일로8길 30 1층</td>
    </tr>
    <tr>
      <th>18</th>
      <td>2</td>
      <td>12</td>
      <td></td>
      <td>좋은날로또</td>
      <td>서울 양천구 지양로 90 외1필지 친화빌딩 1층 104호</td>
    </tr>
    <tr>
      <th>19</th>
      <td>2</td>
      <td>13</td>
      <td></td>
      <td>대박예림이네</td>
      <td>서울 용산구 만리재로 182 1층 우측</td>
    </tr>
    <tr>
      <th>20</th>
      <td>2</td>
      <td>14</td>
      <td></td>
      <td>기장슈퍼</td>
      <td>부산 기장군 차성동로 69</td>
    </tr>
    <tr>
      <th>21</th>
      <td>2</td>
      <td>15</td>
      <td></td>
      <td>G마트</td>
      <td>부산 북구 백양대로 1024</td>
    </tr>
    <tr>
      <th>22</th>
      <td>2</td>
      <td>16</td>
      <td></td>
      <td>복권천국</td>
      <td>부산 해운대구 해운대로 620 1층 114호(우동, 해운대 라뮤에뜨)</td>
    </tr>
    <tr>
      <th>23</th>
      <td>2</td>
      <td>17</td>
      <td></td>
      <td>라온로또</td>
      <td>대구 수성구 달구벌대로631길 3</td>
    </tr>
    <tr>
      <th>24</th>
      <td>2</td>
      <td>18</td>
      <td></td>
      <td>무지개에서꿈을이루자</td>
      <td>인천 남동구 남동대로733번길 3</td>
    </tr>
    <tr>
      <th>25</th>
      <td>2</td>
      <td>19</td>
      <td></td>
      <td>노다지복권방</td>
      <td>인천 미추홀구 한나루로 400 학익시장 외7필지125호</td>
    </tr>
    <tr>
      <th>26</th>
      <td>2</td>
      <td>20</td>
      <td></td>
      <td>대박신화로또판매점</td>
      <td>인천 미추홀구 인하로 267 1층</td>
    </tr>
    <tr>
      <th>27</th>
      <td>2</td>
      <td>21</td>
      <td></td>
      <td>우리동네마트(무한유통)</td>
      <td>광주 광산구 장신로 68  101호</td>
    </tr>
    <tr>
      <th>28</th>
      <td>2</td>
      <td>22</td>
      <td></td>
      <td>유성코아복권슈퍼</td>
      <td>대전 유성구 문화원로6번길 103 코아마트</td>
    </tr>
    <tr>
      <th>29</th>
      <td>2</td>
      <td>23</td>
      <td></td>
      <td>미니슈퍼</td>
      <td>대전 중구 유천로 47</td>
    </tr>
    <tr>
      <th>...</th>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
      <td>...</td>
    </tr>
    <tr>
      <th>40</th>
      <td>2</td>
      <td>34</td>
      <td></td>
      <td>황금돼지복권방</td>
      <td>경기 부천시 중동로248번길 55 1층 107호(중동, 무광 프라자)</td>
    </tr>
    <tr>
      <th>41</th>
      <td>2</td>
      <td>35</td>
      <td></td>
      <td>돈워리복권방</td>
      <td>경기 성남시 중원구 둔촌대로 351 1층 일부</td>
    </tr>
    <tr>
      <th>42</th>
      <td>2</td>
      <td>36</td>
      <td></td>
      <td>능곡나눔로또복권방</td>
      <td>경기 시흥시 장현능곡로 178 능곡타운 104호</td>
    </tr>
    <tr>
      <th>43</th>
      <td>2</td>
      <td>37</td>
      <td></td>
      <td>일등로또복권방</td>
      <td>경기 안산시 단원구 선부로 229</td>
    </tr>
    <tr>
      <th>44</th>
      <td>2</td>
      <td>38</td>
      <td></td>
      <td>송추장흥로또</td>
      <td>경기 양주시 호국로 511</td>
    </tr>
    <tr>
      <th>45</th>
      <td>2</td>
      <td>39</td>
      <td></td>
      <td>복권닷컴</td>
      <td>강원 양양군 양양로 62</td>
    </tr>
    <tr>
      <th>46</th>
      <td>2</td>
      <td>40</td>
      <td></td>
      <td>행운유통</td>
      <td>강원 원주시 남원로 656 1층</td>
    </tr>
    <tr>
      <th>47</th>
      <td>2</td>
      <td>41</td>
      <td></td>
      <td>오창중앙복권</td>
      <td>충북 청주시 청원구 중심상업로 47 103호</td>
    </tr>
    <tr>
      <th>48</th>
      <td>2</td>
      <td>42</td>
      <td></td>
      <td>로또나라</td>
      <td>충남 보령시 구시4길 40 세븐일레븐 보령구시점</td>
    </tr>
    <tr>
      <th>49</th>
      <td>2</td>
      <td>43</td>
      <td></td>
      <td>활력</td>
      <td>충남 서산시 고운로 202</td>
    </tr>
    <tr>
      <th>50</th>
      <td>2</td>
      <td>44</td>
      <td></td>
      <td>777천하명당</td>
      <td>충남 서천군 충절로 54</td>
    </tr>
    <tr>
      <th>51</th>
      <td>2</td>
      <td>45</td>
      <td></td>
      <td>행복선택복권방</td>
      <td>충남 천안시 동남구 영성로 46 이불나라</td>
    </tr>
    <tr>
      <th>52</th>
      <td>2</td>
      <td>46</td>
      <td></td>
      <td>한솔제지 오거리로또</td>
      <td>충남 천안시 동남구 행정길 9 오리사냥</td>
    </tr>
    <tr>
      <th>53</th>
      <td>2</td>
      <td>47</td>
      <td></td>
      <td>탑복권방</td>
      <td>전북 전주시 덕진구 진버들1길 36-4</td>
    </tr>
    <tr>
      <th>54</th>
      <td>2</td>
      <td>48</td>
      <td></td>
      <td>운수대통복권샵</td>
      <td>전북 전주시 완산구 중화산로 101</td>
    </tr>
    <tr>
      <th>55</th>
      <td>2</td>
      <td>49</td>
      <td></td>
      <td>대흥당</td>
      <td>전북 정읍시 관통로 102</td>
    </tr>
    <tr>
      <th>56</th>
      <td>2</td>
      <td>50</td>
      <td></td>
      <td>남악복권방</td>
      <td>전남 목포시 남악1로52번길 2</td>
    </tr>
    <tr>
      <th>57</th>
      <td>2</td>
      <td>51</td>
      <td></td>
      <td>행운복권</td>
      <td>전남 무안군 영산로 1693 1층</td>
    </tr>
    <tr>
      <th>58</th>
      <td>2</td>
      <td>52</td>
      <td></td>
      <td>조례로또복권방</td>
      <td>전남 순천시 봉화2길 58 조례로또복권방</td>
    </tr>
    <tr>
      <th>59</th>
      <td>2</td>
      <td>53</td>
      <td></td>
      <td>옥좌로또점</td>
      <td>경북 경주시 내외로 10 좌측4번째상가</td>
    </tr>
    <tr>
      <th>60</th>
      <td>2</td>
      <td>54</td>
      <td></td>
      <td>스타마트</td>
      <td>경북 구미시 임은길 15</td>
    </tr>
    <tr>
      <th>61</th>
      <td>2</td>
      <td>55</td>
      <td></td>
      <td>행운로또방</td>
      <td>경남 김해시 장등로19번길 15 103호</td>
    </tr>
    <tr>
      <th>62</th>
      <td>2</td>
      <td>56</td>
      <td></td>
      <td>일등당첨명동점</td>
      <td>경남 양산시 대운로 185 101호 복권판매점</td>
    </tr>
    <tr>
      <th>63</th>
      <td>2</td>
      <td>57</td>
      <td></td>
      <td>행복 복권판매점</td>
      <td>경남 양산시 반회서6길 9 7호</td>
    </tr>
    <tr>
      <th>64</th>
      <td>2</td>
      <td>58</td>
      <td></td>
      <td>금산복권방</td>
      <td>경남 진주시 금산순환로 3 102호</td>
    </tr>
    <tr>
      <th>65</th>
      <td>2</td>
      <td>59</td>
      <td></td>
      <td>로또명당</td>
      <td>경남 창원시 마산합포구 문화동13길 17,(창포동3가)</td>
    </tr>
    <tr>
      <th>66</th>
      <td>2</td>
      <td>60</td>
      <td></td>
      <td>로또잘되는집</td>
      <td>경남 창원시 성산구 신촌로 21 유신상가 19호</td>
    </tr>
    <tr>
      <th>67</th>
      <td>2</td>
      <td>61</td>
      <td></td>
      <td>세븐일레븐진해경화위브점</td>
      <td>경남 창원시 진해구 조천로 29 세븐일레븐</td>
    </tr>
    <tr>
      <th>68</th>
      <td>2</td>
      <td>62</td>
      <td></td>
      <td>은혜슈퍼</td>
      <td>제주 제주시 연동10길 19</td>
    </tr>
    <tr>
      <th>69</th>
      <td>2</td>
      <td>63</td>
      <td></td>
      <td>제주대림점</td>
      <td>제주 제주시 과원북2길 48</td>
    </tr>
  </tbody>
</table>
<p>70 rows × 5 columns</p>
</div>


