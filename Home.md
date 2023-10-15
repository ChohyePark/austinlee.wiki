# 📑 개발 내용

## 크롤링

오스틴리의 홈페이지를 만들 때 가장 중요한건 작가의 작품 데이터였다. 홈페이지에 고작 메인 작품 몇개만 넣고 싶지는 않았다. <br/>
그래서 크롤링을 사용해서 많은 양의 데이터를 모으기로 했다. 내가 알지 못했던 작품의 정보들까지 알 수 있으니 일석이조잖아요 😜 <br/>
크롤링을 할 사이트는 내가 처음 오스틴리의 작품을 발견한 페레스 프로젝트 사이트(https://peresprojects.com) 로 정했다 <br/>

### 💡 CORS에러

```
  const getHtml = async () => {
    return await axios.get('https://peresprojects.com/ko/artists/30-austin-lee/');
  };
```
<img width="800" src="https://github.com/ChohyePark/algorithm/assets/122193843/23ea73f0-101f-4329-9f06-fd36cf2b7d69">

axios로 위와 같은 url을 호출하니 바로 CROS에러에 걸려버렸다.api서버쪽에서 헤더에 Access-Control-Allow-Origin을 열어주지 않아서 <br/>
생기는 문제였다. 그렇다면 프록시 설정으로 해결해보자

package.json
```
  "proxy": "https://peresprojects.com"
```

fullpage.js
```
 const getHtml = async () => {
    return await axios.get('/ko/artists/30-austin-lee/');
  };
```

### Cheerio

받아온 html 데이터를 확인하고, 원하는 정보를 얻을 수 있는 영역을 추려냈다. <br/>
밑줄 그어진 부분들이 내가 얻어야 할 작품의 정보들이다

![ㅇㄴㅇㄴㅇ 001](https://github.com/ChohyePark/algorithm/assets/122193843/f6482477-f439-40f7-9d8b-e6a61f32a5bb)

#### 💡 img src 처리 
img src로 정보를 불러오려고 하니 undefined 문제가 생겼다. 그래서 data-responsive-src 정보를 불러왔더니 다행히 이미지 <br/>
주소가 불러와졌다 하지만 저 긴~주소들이 전부 나왔다 😰 그래서 substring 함수를 통해서 원하는 첫번째 이미지 주소만 잘라냈다 <br/>

전체 코드
```
      const $ = cheerio.load(html.data);
      const $arts = $('ul>li.item');
      const tmp = [];

      $arts.each(function (i, element) {
        tmp[i] = {
          title: $(this).find('span.title_and_year_title').text(),
          year: $(this).find('span.title_and_year_year').text(),
          medium: $(this).find('div.medium').text(),
          img: $(this)
            .find('span.image img')
            .attr('data-responsive-src')
            .substring(
              $(this)
                .find('span.image img')
                .attr('data-responsive-src')
                .indexOf('http'),
              $(this)
                .find('span.image img')
                .attr('data-responsive-src')
                .indexOf('.jpg')
            ),
        };
      });
```
#### 데이터 확인 
<img width="800" alt="스크린샷 2023-10-15 오전 12 24 51" src="https://github.com/ChohyePark/algorithm/assets/122193843/b7d7519d-1a39-4efa-be76-98450eed1b77">


## Canvas 
보통 홈페이지에서 그림같은 작품을 볼때 그림이 일렬로 쭉 나열되어 있거나, 슬라이드를 넘기면서 작품을 보는데 <br/>
이런 방식 말고 오스틴리의 키치하고 재미있는 작품을 사용자가 더 즐겁게 감상할 수 있는 다른 방법에 대해서 고민해봤다. <br/>
(뜬금) 마우스로 그림을 그린다는 느낌으로 한장 한장 넘기면 재미있지 않을까? 🤔 처음에는 그저 상상뿐이었지만 <br/>
내가 머릿속으로 상상하는 기능을 직접 구현해보기로했다. html 문서 내부에 그림을 그릴 수 있는 canvas를 활용해보자! <br/>

일단 밑그림 👇🏻

<img width="400" hegiht = "400" src="https://github.com/ChohyePark/macaroonProject/assets/122193843/e8563299-4c77-4054-81b2-d5c57c3ca998">
<br/>
<br/>

캔버스 화면에 마우스를 대고 그린다 => 일정부분 그려지면 페이드 인아웃 효과로 해당 이미지로 업데이트 => 무한반복 <br/>

여기서 중요한건! 마우스로 그릴때 캔버스 밑에있는 background 이미지가 다음 업데이트 될 캔버스 이미지와 같아야했다.<br/>
이미지 주소가 배열안에 있으니 배열 인덱스를 state로 관리하면서 프레임에 이미지를 로드 시킬때 같이 업데이트 시켰다. <br/>

![인덱스스스ㅡ 001](https://github.com/ChohyePark/austinlee/assets/122193843/c06cb99a-b814-42a5-8b84-23d3484bcc8b)









