# Tasks

- https://github.com/prettier/prettier/issues/648
  - Check the `printComment()` function here: https://github.com/prettier/prettier/blob/master/src/comments.js#L678
  - In a `CommentBlock`, only the first line is indented properly and the rest is printed as is.
  - See if it's possible to use the `loc.end` property (line, column) to re-align all the comments.
