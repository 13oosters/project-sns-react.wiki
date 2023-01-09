# 🎨 Basics


## `1️⃣` Styled-Components를 ****사용하는 이유****

**`styled-components`**는 JavaScript의 태그가 지정된 `템플릿 리터럴`과 `CSS`의 기능을 사용해, 컴포넌트에 반응하는 스타일을 제공하는 `CSS-in-JS` 스타일링을 위한 프레임워크이다. 

스타일드 컴포넌트는 리액트 컴포넌트를 스타일링하기 위한 CSS를 향상하기 위해 존재한다. 이는 단일 사용 사례에 집중함으로써 개발자의 경험과 유저가 보는 화면을 최적화하기 위함이다.

### styled-components가 제공하는 것

- **자동 critical CSS**: styled-components 는 페이지에 렌더링되는 구성 요소를 추적하고 해당 스타일만 자동으로 주입한다. code splitting과 결합하면 사용자가 필요로 하는 최소한의 코드를 로드할 수 있다.
- **클래스명 오류 절감** : styled-components는 스타일에 대해 고유한 클래스 네임을 생성한다. 중복, 겹침, 스펠링 오류에 대해 걱정하지 않아도 된다.
- **쉬운** **CSS 삭제** : 그냥 CSS를 사용할 때는 클래스 이름이 코드 어디에서 사용되는지 알기 어려울 수 있지만, styled-components는 모든 스타일링이 특정 컴포넌트와 묶여 있기 때문에 명시적이다. 만약 컴포넌트가 사용되지 않거나 삭제되는 경우에는 모든 스타일도 함께 삭제된다.
- **간단한 동적 스타일링** : 수십 개의 클래스를 수동으로 관리할 필요 없이, props 또는 전역 테마를 기반으로 컴포넌트의 스타일을 조정하는 것이 간단하고 직관적이다.
- **손쉬운 유지 관리** : 컴포넌트에 영향을 주는 스타일을 찾기 위해 여러 파일을 뒤질 필요가 없으므로, 코드베이스가 아무리 크더라도 유지 관리가 쉽다.
- **자동 vendor prefixing** : CSS를 현재 표준에 맞게 작성하고 나머지는 스타일 컴포넌트가 처리하도록 한다.

### + styled-components의 장점

1. CSS 파일을 열 필요 없이 JS 파일에서 바로 스타일을 넣을 수 있다. (CSS-in-JS)
2. 컴포넌트에 적은 스타일이 다른 JS 파일로 오염되지 않는다.
3. 컴포넌트에 적은 스타일은 html 페이지의 `<style>` 태그에 넣어서 페이지 로딩 시간이 단축된다.
4. CSS 파일에서 다른 JS 파일에 간섭하지 않는 ‘모듈화’ 기능을 제공한다. (모듈성)
    1. `컴포넌트명.module.css` 로 CSS 파일 작명하면 된다.
    2. `컴포넌트명.js` 파일에서 import해서 쓰면 그 스타일은 `컴포넌트명.js` 파일에만 적용된다.
    3. CSS의 컴포넌트화로 스타일시트의 파일을 유지보수할 필요가 없다.
5. props를 재활용할 수 있다.
6. JavaScript와 CSS 사이의 상수와 함수를 쉽게 공유할 수 있다. 

/*(CSS-in-JS의 경우 번들의 크기가 커지고 인터랙션한 페이지일 경우 CSS 파일을 따로 관리하는 방법에 비해 느린 성능을 보여줄 수 도 있다는 단점이 있다.) → “@@한 단점~~이 있지만 $$한 이유로 채택했다” 이런 흐름으로 가야할지?*/

## 2️⃣ 설치법

```
# npm 사용시
npm install --save styled-components

# yarn 사용시
yarn add styled-components

```

 yarn을 사용할 경우, 주 버전 범위에 해당하는 항목을 추가하는 것이 좋다. 이렇게 하면 프로젝트에 여러 버전의 스타일 컴포넌트가 설치되어 발생하는 류의 문제를 피할 수 있다.

```json
{
  "resolutions": {
    "styled-components": "^5"
  }
}

```

**NOTE**

> [[Babel plugin](https://styled-components.com/docs/tooling#babel-plugin)](https://styled-components.com/docs/tooling#babel-plugin)도 사용하는 것이 좋다. 더 읽기 쉬운 클래스명, 서버사이드렌더링 호환성, 작은 번들 등과 같은 이점을 제공한다.
> 

## 3️⃣ 시작하기

styled-components는 템플릿 리터럴을 활용해 컴포넌트의 스타일을 지정하고, 컴포넌트와 스타일 간의 매핑을 제거한다.

```jsx
// <h1>태그와 스타일을 렌더링할 Title 컴포넌트 만들기
const Title = styled.h1`
  font-size: 1.5em;
  text-align: center;
  color: palevioletred;
`;
// <section> 태그와 스타일을 렌더링할 Wrapper 컴포넌트 만들기
const Wrapper = styled.section`
  padding: 4em;
  background: papayawhip;
`;
// Title과 Wrapper 컴포넌트를 사용
render(
  <Wrapper>
    <Title>
      Hello World!
    </Title>
  </Wrapper>
);

Hello World!
```

**NOTE**

> CSS규칙은 자동적으로 vendor prefix가 붙고, styled-components 가 이를 처리한다. 
스타일드 컴포넌트는 CSS 규칙을 접두사로 지정하기 위해 내부적으로 stylis.js 패키지를 사용한다.
> 

## 4️⃣ **props 기반으로 적용하기**

props를 기반으로 적용하기 위해, 스타일컴포넌트의 템플릿 리터럴에 함수를 전달할 수 있다.

```jsx
const Button = styled.button`
  /* primary prop에 기반한 색상 설정 */
  background: ${props => props.primary ? "palevioletred" : "white"};
  color: ${props => props.primary ? "white" : "palevioletred"};
  font-size: 1em;
  margin: 1em;
  padding: 0.25em 1em;
  border: 2px solid palevioletred;
  border-radius: 3px;
`;
render(
  <div>
    <Button>Normal</Button>
    <Button primary>Primary</Button>
  </div>
);

NormalPrimary

```

## 5️⃣


--------------------------------------------------
## 9️⃣  **Pseudoelements, pseudoselectors, and nesting**

styled-components에서 가상요소 선택자,가상요소, 중첩을 이용할때 Sass문법문법인 ‘&’를 사용한다.

- 단일 ‘&’ 인 경우
    - 구성요소의 모든 인스턴스를 나타낸다.
    - 가상요소 선택자, 가상요소, 중첩이 가능하다.
    - **예시**
        
        ```jsx
        const UniAfter = styled.div`
            &:after {
            content: "!!";
        }`
        ```
        
        ![Untitled](https://s3-us-west-2.amazonaws.com/secure.notion-static.com/5bdf3b0d-af27-4b62-9af9-6e2883802dff/Untitled.png)
        
        ```jsx
        const Thing = styled.div.attrs((/* props */) => ({ tabIndex: 0 }))`
          color: blue;
          
          //가상 클래스 선택자 
          &:hover {
            color: red;  //<Thing>요소에 hover시 색이 red로 변한다.
          }
          //형제 선택자
          & ~ & {
            background: tomato; // <Thing>아래에 있는 형제인 모든 <Thing>요소를 선택한다.
          }
          //형제 선택자
          & + & {
            background: lime; // <Thing>다음의 <Thing> 요소를 선택
          }
        
          &.something {
            background: orange; //".something"클래스를 가지는 <Thing>
          }
        
          .something-else & {
            border: 1px solid; // ".something-else"인 클래스명을 가지는 요소 내부의 <Thing>을 선택
          }
        `
        
        render(
          <>
            <Thing>Hello world!</Thing>
            <Thing>How ya doing?</Thing>
            <Thing className="something">The sun is shining...</Thing>
            <div>Pretty nice day today.</div>
            <Thing>Don't you think?</Thing>
            <div className="something-else">
              <Thing>Splendid.</Thing>
            </div>
          </>
        )
        ```
        

- ‘&&’ 일때
    - 구성 요소의 인스턴스를 나타낸다
    - 이는 조건부 스타일 적용한다.
    - 특정 구성 요소의 모든 인스턴스에 스타일을 적용할 필요가 없을 때 사용한다.
    - **예시**
        
        ```jsx
        const Thing = styled.div`
           && {
             color: blue;
           }
         `
        
         const GlobalStyle = createGlobalStyle`
           div${Thing} {
             color: red;
           }
         `
        
         render(
           <>
             <GlobalStyle />
        			{/*blue로 출력*/}
             <Thing>
               I'm blue, da ba dee da ba daa 
             </Thing>
           </>
         )
        ```
        
- ‘&’없이 선택자를 사용하는 경우
    - 요소의 하위 항목을 선택하고 싶을 때 하위 항목에 해당하는 클래스 선택자를 사용한다.
    - 셀렉터가 구성 요소의 하위 항목을 참조한다.
    - 예시
        
        ```jsx
        const Thing = styled.div`
          color: blue;
        
          .something {
            border: 1px solid; // an element labeled ".something" inside <Thing>
            display: block;
          }
        `
        
        render(
          <Thing>
            <label htmlFor="foo-button" className="something">Mystery button</label>
            <button id="foo-button">What do I do?</button>
          </Thing>
        )
        ```
        

## 1️⃣0️⃣****Attaching additional props****

- 스타일에서 html의 attribute를 설정 할 수 있다.
- attrs는 attribute를 삽입하기 위한 메서드이다.
- attrs을 사용하여 inline-style을 지정 할 수 있다.
- 원하는 style에 따라 html의 속성이 변하지 않을 때 사용하면 유용하다.
    - type
    - inline-style

```jsx
const Input = styled.input.attrs({required:true})`
	
`

function A (){
		return (
			<div>
					<Input type='email'/>
					<Input type='password'/>
			</div>
	)
}
```

- attrs속성은 overriding이 된다.

```jsx
const Input = styled.input.attrs(props => ({
  type: "text",
  size: props.size || "1em",
}))`
  border: 2px solid palevioletred;
  margin: ${props => props.size};
  padding: ${props => props.size};
`;

// Input's attrs will be applied first, and then this attrs obj
const PasswordInput = styled(Input).attrs({
  type: "password",
})`
  // similarly, border will override Input's border
  border: 2px solid aqua;
`;

render(
  <div>
    <Input placeholder="A bigger text input" size="2em" />
    <br />
    {/* Notice we can still use the size attr from Input */}
    <PasswordInput placeholder="A bigger password input" size="2em" />
  </div>
);
```

attrs 오버라이딩이 되기 때문에 input type이 text인 요소와 password인 요소가 출력된다.

## 1️⃣1️⃣ ****Animations****

@keyframes가 포함된 CSS 애니메이션은 단일 구성 요소로 범위가 지정되지 않는다. @keyframes을 글로벌하게 만들면 충돌이 야기될 수 있다. 따라서 앱 전체에서 사용할 수 있는 고유한 인스턴스를 생성하는 keyframes helper 를 사용한다.

**keyframs helper 사용 방법**

```
//  keyframes 생성
const rotate = keyframes`
  from {
    transform: rotate(0deg);
  }
  to {
    transform: rotate(360deg);
  }
`;
// 2초 동안 통과하는 요소를 회전시키는 구성 요소를 생성
const Rotate = styled.div`
  display: inline-block;
  animation: ${rotate} 2s linear infinite;
  padding: 2rem 1rem;
  font-size: 1.2rem;
`;
render(
  <Rotate>&lt; 💅🏾 &gt;</Rotate>
);

< 💅🏾 >

```

키 프레임은 대응 네이티브에서 지원되지 않는다. 

```
const rotate = keyframes``
// ❌ erro
const styles = `
  animation: ${rotate} 2s linear infinite;
`
// ✅ 
const styles = css`
  animation: ${rotate} 2s linear infinite;
`

```
# 🎨 Advanced Usage

## 1️⃣**Theming**