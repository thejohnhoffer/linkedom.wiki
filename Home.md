TODO for https://github.com/WebReflection/linkedom/pull/104


- [Replace MIME with "mime"](https://github.com/WebReflection/linkedom/pull/104#discussion_r798318394)
  - Maybe, for config, replace WINDOW with "window"
- [Make all Documents configurable](https://github.com/WebReflection/linkedom/pull/104#discussion_r798319011)
  - Move config to Document interface
- [check W3C Standard](https://github.com/WebReflection/linkedom/pull/104#discussion_r798320958)
  - Find all k for which window[k] === document[k]
- [Avoid prototype in window](https://github.com/WebReflection/linkedom/pull/104#discussion_r798320083)
  - Use `hasOwnProperty` instead of `in`