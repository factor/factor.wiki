# Design Ideas

Some ideas that could be discussed and implemented...

## Should call work on words?

The execute word would go away and call would be generic and replace the usages of execute.  For example,

```factor
{ 1 2 3 4 5 } \ even? filter
```

On the other hand, callable would no longer be a subtype of sequence, which would complicate macros that do sequence operations on quotations; they'd need to special-case words to avoid surprising the user with errors.
