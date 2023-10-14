# 📑 개발 기록 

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
img src로 정보를 불러오려고 하니 계속 undefined 문제가 생겼다. 그래서 data-responsive-src 로 불러왔더니 다행히 이미지 <br/>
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
