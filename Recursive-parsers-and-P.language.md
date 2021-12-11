# Recursive Parsers
Sometimes, a parser will need to refer to itself, either directly with a recursive call, or indirectly with a call that is eventually recursive (a.k.a. mutual recursion). For example, let's say you wanted to parse the following language

```bnf
list ::= empty | [A-Za-z0-9]+ "," list 
```

This can technically be parsed by good old fashioned sepBy, but as this is a contrived example we're going to pretend like that function doesn't exist. You may be tempted to try

```lua
local list = P.endOfStream + P.sequence(P.match("[A-Za-z0-9]+") << P.match(","), list)
```

Unfortunately, Lua won't know what you want in this case, language is not bound until after its declaration. Functions don't have the same, restriction, so you may be tempted to wrap this into a function like so:

```lua
function list()
    return P.endOfStream + P.sequence(P.match("[A-Za-z0-9]+") << P.match(","), list())
end
```

This has another problem, if you call list() then it will always stack overflow as Lua is an eagerly evaluated language, and there is no real base case here. To get around this, the P.language function is provided to break the unbounded recursion:
```lua
local listLang = {}
function listLang:list()
    return P.endOfStream + P.sequence(P.match("[A-Za-z0-9]+") << P.match(","), self:list())
end
local parser = P.language(listLang):list()
```
This works by providing a parser self:list() which delays the evaluation of listLang:list() until it's absolutely necessary. If instead inside listLang:list() you then called listLang:list() you would end up with the same issue. That's why I suggest not binding this intermediate and instead using Lua's single table function call
```lua
local listLang = P.language {
    list = function(lang)
        return P.endOfStream + P.sequence(P.match("[A-Za-z0-9]+") << P.match(","), lang:list())
    end
}
local parser = listLang:list()
```
This way there is no temptation to accidentally create stack overflows.