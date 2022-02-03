TODO for https://github.com/WebReflection/linkedom/pull/104


- [Replace MIME with "mime"](https://github.com/WebReflection/linkedom/pull/104#discussion_r798318394)
  - Maybe, for config, replace WINDOW with "window"
- [move config to Document interface](https://github.com/WebReflection/linkedom/pull/104#discussion_r798319011)
- [check W3C Standard](https://github.com/WebReflection/linkedom/pull/104#discussion_r798320958)
  - find all k for which window[k] === document[k]
- [Avoid prototype in window](https://github.com/WebReflection/linkedom/pull/104#discussion_r798320083)
  - `hasOwnProperty` instead of `in`