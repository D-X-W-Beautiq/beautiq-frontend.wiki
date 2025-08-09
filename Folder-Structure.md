```

|-- 📁 public
|-- 📁 src
    |-- 📁 asset
	      |-- 📁 svgs
	      |-- 📁 images
    |-- 📁 apis (서버 통신 함수)
    |-- 📁 components
	      |-- 📁 commons (button , input 등 재사용의 가장 작은 단위)
    |-- 📁 constants(상수)
    |-- 📁 pages(페이지 단위 컴포넌트, 라우팅 기준이 되는 컴포넌트)
   	    |-- 📁 Apage
            |-- 📁components (컴포넌트들) 
            |-- 📁constants (상수) 
            |-- 📁types (타입정의) 
            |-- 📁hooks (custom hooks) 
            |-- 📁utils (유틸 함수) 
            |-- Apage.tsx
            |-- Apage.styled.ts
        |-- 📁 Bpage
        |-- 📁 Cpage
   |-- 📁 hooks (커스텀 훅을 담아두는 폴더)
   |-- 📁 styles (GlobalStyles , theme.ts 등)
   |-- 📁 stores (전역상태관리)
   |-- 📁 utils (재사용이 높은 함수모음 폴더)
   |-- 📁 types
   |-- 📁 routes 
       |-- Router.tsx (라우터 파일)
|-- App.tsx
|-- main.tsx
|-- eslint.config.js
|-- .gitignore
|-- .prettierrc.json
|-- .stylelintrc.json
|-- README.md
|-- package.json
|-- tsconfig.json
|-- yarn.lock
```