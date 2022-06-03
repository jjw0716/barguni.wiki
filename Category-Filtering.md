## Category Filtering

```jsx
  문자열이 카테고리에 해당하는 단어를 포함하고 있는지 검사하는 기능을 한다.
```

- 카테고리 수집

  ```
    Selenium을 이용한 크롤링을 통해 쿠팡의 식품 카테고리의 세부 항목들을 수집하였다.
  ```

- 자료구조

  ```
    Trie 구조를 사용하여 문자열 한 번 검사 시
    O(n) (n: 검사하는 문자열 길이) 내에
    필터링이 이루어 질 수 있도록 구현하였다.
  ```

    <img src="README_Receipt_OCR.assets/trie.png" height="45%" width="45%">
