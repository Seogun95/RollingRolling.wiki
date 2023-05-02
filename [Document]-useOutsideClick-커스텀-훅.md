
## useOutsideClick 커스텀 훅 설명
```jsx
import { useEffect } from 'react';

function useOutsideClick(ref, handler) {
  useEffect(() => {
    // 클릭 이벤트 리스너
    const listener = (event) => {
      // ref가 없거나, 이벤트 타겟이 ref의 현재 DOM 요소 내부에 있다면 무시
      if (!ref.current || ref.current.contains(event.target)) {
        return;
      }

      // 외부 클릭 핸들러 호출
      handler(event);
    };

    // mousedown 이벤트에 리스너를 등록
    document.addEventListener('mousedown', listener);

    // 컴포넌트 unmount 시, 이벤트 리스너를 제거
    return () => {
      document.removeEventListener('mousedown', listener);
    };
  }, [ref, handler]);
}

export default useOutsideClick;
```

## 사용 방법
1. 컴포넌트에서 useOutsideClick 훅 임포트
2. 외부 클릭을 감지할 DOM 요소에 대한 ref를 생성하고, 외부 클릭 이벤트에 대한 핸들러 함수를 정의
3. useOutsideClick 훅에 ref와 핸들러 함수를 전달하여 사용

```jsx
import React, { useRef } from 'react';
import useOutsideClick from './useOutsideClick';

function MyComponent() {
  const myElementRef = useRef();

  const handleOutsideClick = (event) => {
    console.log('외부 클릭 감지:', event);
  };

  useOutsideClick(myElementRef, handleOutsideClick);

  return <div ref={myElementRef}>내부 요소</div>;
}

export default MyComponent;
```

