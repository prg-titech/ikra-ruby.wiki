## Detect Loop Automatically

```ruby
a = Array.pnew(100)

while a.preduce(:+) < 100
    a = a.pmap do |i| i + 1 end
end
```

* Not clear how to detect loop
* Does not work well with current implementation of kernel fusion


## Explicit API for Iterative Operations

### Annotated Code Area
```ruby
a = Array.pnew(100)

Ikra::IterativeUpdate.new(iterations: 100) do
    a = a.pmap do |i| i + 1 end
end
```

```ruby
a = Array.pnew(100)

Ikra::IterativeUpdate.new do
    if a.preduce(:+) < 100
        a = a.pmap do |i| i + 1 end
    else
        Ikra.break
    end
end
```

### Cascaded Operations Notation
```ruby
a = Array.pnew(100)

Ikra::IterativeUpdate.new do
    update.pmap(a) do |i| i + 1 end
    run_until.countDown(100)
end
```

```ruby
a = Array.pnew(100)

Ikra::IterativeUpdate.new do
    update.pmap(a) do |i| i + 1 end
    update.pstencil(b, [-1, 0, 1]) do |a, b, c| a + b + c end
    run_until.preduce(a.pzip(b)) >= 100
end
```

```ruby
a = Array.pnew(100)

update_a = a.pmap do |i|
    i + 1
end

update_b = b.pstencil([-1, 0, 1]) do |a, b, c|
    a + b + c
end

Ikra::IterativeUpdate.new(
    updates: [update_a, update_b],
    until: 100)

Ikra::IterativeUpdate.new(
    updates: [update_a, update_b],
    until: update_a.preduce(:+) >= 100)
```
