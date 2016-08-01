**Index:**

- [Why doesn't tooltip show when used on an `img` or `input` tag?](https://github.com/chinchang/hint.css/wiki/_new#why-doesnt-tooltip-show-when-used-on-an-img-or-input-tag)


### Why doesn't tooltip show when used on an `img` or `input` tag?

Hint.css (or any tooltip library which is CSS only) works with generated content pseudo elements (:after & :before). These pseudo elements are not supported by all tags. For eg. `img`, `input`, `select` are some tags which cannot have pseudo generated content. This is the reason why tooltips don't work when used on such tags.

**Solution**

Recommended way is to wrap such tags into some other generic `div` or `span` tag and put the tooltip on those wrapping tags instead. Eg. `<div aria-label="My tooltip" class="hint--top"> <img src="some-image.png"/> </div>`
