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

Ikra::IterativeComputation.new(iterations: 100) do
    a = a.pmap do |i| i + 1 end
end
```

```ruby
a = Array.pnew(100)

Ikra::IterativeComputation.new do
    if a.preduce(:+) < 100
        a = a.pmap do |i| i + 1 end
    elsif a.preduce(:+) < 150
        # ...
    else
        Ikra.break
    end
end
```

* High degree of freedom inside block of `IterativeComputation`
* Cannot reuse current symbolic execution approach
* Problem: The programmer can write arbitrary code inside the block and we have to analyze it without executing it

### Cascaded Operations Notation
The following examples provide a more restricted API, which should be much easier to implement. We could start implementing such a design first and then try to detect patterns like the first example. Such easy patterns can then be translated in a straight-forward way.

```ruby
a = Array.pnew(100)

Ikra::IterativeComputation.new do
    update.pmap(a) do |i| i + 1 end
    run_until.countDown(100)
end
```

```ruby
a = Array.pnew(100)

Ikra::IterativeComputation.new do
    update.pmap(a) do |i| i + 1 end
    update.pstencil(b, [-1, 0, 1]) do |a, b, c| a + b + c end
    run_until.preduce(a.pzip(b)) >= 100
end
```

Out of all the examples in this section, this third example looks most readable/understandable to me.

```ruby
a = Array.pnew(100)

# Update code
update_a = a.pmap do |i|
    i + 1
end

update_b = b.pstencil([-1, 0, 1]) do |a, b, c|
    a + b + c
end

# Update with a fixed number of iterations
Ikra::IterativeComputation.new(
    updates: [update_a, update_b],
    until: 100)

# Update with a non-constant number of iterations
result = Ikra::IterativeComputation.new(
    updates: {a: update_a, b: update_b},
    until: update_a.preduce(:+) >= 100)

# Read the result from `result`
result_a = result[:a]
result_b = result[:b]

# Start execution when accessing result (similarly to symbolic execution in all other cases)
result_a[0]
```

### Example: Himeno Benchmark
```ruby
# Initialize matrices
a = Array.pnew(dimensions: [I_MAX, J_MAX, K_MAX, 4]) do |i, j, k, l|
    if l == 3
        1.0 / 6.0
    else
        0.0
    end
end

b = Array.pnew(dimensions: [I_MAX, J_MAX, K_MAX, 3]) do |i, j, k, l|
    0.0
end

c = Array.pnew(dimensions: [I_MAX, J_MAX, K_MAX, 3]) do |i, j, k, l|
    1.0
end

p = Array.pnew(dimensions: [I_MAX, J_MAX, K_MAX]) do |i, j, k, l|
    (k * k).to_f / (K_MAX - 1) / (K_MAX - 1)
end

bnd = Array.pnew(dimensions: [I_MAX, J_MAX, K_MAX]) do |i, j, k, l|
    1.0
end

wrk = Array.pnew(dimensions: [I_MAX, J_MAX, K_MAX]) do |i, j, k, l|
    0.0
end

updated_p = p.pstencil(Ikra::Stencil3, 0).with_index do |values, index|
    i = index[0]
    j = index[1]
    k = index[2]

    s0 = a[i][j][k][0] * values[1][0][0] + 
    a[i][j][k][1] * values[0][1][0] +
    a[i][j][k][2] * values[0][0][1] +
    # ... +
    wrk[i][j][k]

    ss = (s0 * a[i][j][k][3] - values[0][0][0]) * bnd[i][j][k]
    
    # Result of stencil computation
    values[0][0][0] + OMEGA * ss
end

result = Ikra::IterativeComputation.new(
    updates: {p: update_p},
    until: 100)

# Start execution
result[:p][0]
```

TODO list for this example:
* `values` should be a multi-dimensional array and be accessed with relative indices (offsets)
* `Ikra::Stencil3` etc. still undefined
* Support passing in array commands as lexical variables (only works for scalar values and real arrays)
* Implement `IterativeComputation`

### Aggregation of Scalar Values
With explicit `map`:
```ruby
# Initialize matrices
p = Array.pnew(dimensions: [I_MAX, J_MAX, K_MAX]) do |i, j, k, l|
    (k * k).to_f / (K_MAX - 1) / (K_MAX - 1)
end

updated_p = p.pstencil(Ikra::Stencil3, 0).with_index do |values, index|
    i = index[0]
    j = index[1]
    k = index[2]

    s0 = a[i][j][k][0] * values[1][0][0] + 
    a[i][j][k][1] * values[0][1][0] +
    a[i][j][k][2] * values[0][0][1] +
    # ... +
    wrk[i][j][k]

    ss = (s0 * a[i][j][k][3] - values[0][0][0]) * bnd[i][j][k]
    
    # Result of stencil computation
    values[0][0][0] + OMEGA * ss
end

reduced_p = update_p.preduce(:+)

aggregated_p = [0].pmap do |i|
    i + reduced_p.value
end

result = Ikra::IterativeComputation.new(
    updates: {p: update_p, aggregate: aggregated_p},
    until: 100)

# Start execution
result[:p][0]
result[:aggregated_p].value
```

TODO for this example:
* `aggregated_p.value` as shortcut for `aggregated_p[0]`
* Support using `ArrayReduceCommand` as lexical variable in parallel section


By writing to lexical variable:
```ruby
# Initialize matrices
p = Array.pnew(dimensions: [I_MAX, J_MAX, K_MAX]) do |i, j, k, l|
    (k * k).to_f / (K_MAX - 1) / (K_MAX - 1)
end

gsoa = 0

updated_p = p.pstencil(Ikra::Stencil3, 0).with_index do |values, index|
    i = index[0]
    j = index[1]
    k = index[2]

    s0 = a[i][j][k][0] * values[1][0][0] + 
    a[i][j][k][1] * values[0][1][0] +
    a[i][j][k][2] * values[0][0][1] +
    # ... +
    wrk[i][j][k]

    ss = (s0 * a[i][j][k][3] - values[0][0][0]) * bnd[i][j][k]
    
    # Update lexical variable; must be a commutative (and associative?) operation!
    # Otherwise: raise warning
    # Allow only single update (e.g.; gsoa += and later/or gsoa *= could case a race condition and is forbidden)
    gsoa = gsoa + ss * ss

    # Result of stencil computation
    values[0][0][0] + OMEGA * ss
end

result = Ikra::IterativeComputation.new(
    updates: {p: update_p},
    until: 100)

# Start execution
result[:p][0]
puts gsoa
```

### Access Previous Iteration Values
```ruby
p = Array.pnew(dimensions: [I_MAX, J_MAX, K_MAX]) do |i, j, k, l|
    (k * k).to_f / (K_MAX - 1) / (K_MAX - 1)
end

updated_p = Ikra::IterativeUpdate.new(p).pstencil(Ikra::Stencil3, 0).with_index do |values, index|
    i = index[0]
    j = index[1]
    k = index[2]

    s0 = a[i][j][k][0] * values[1][0][0] + 
    a[i][j][k][1] * values[0][1][0] +
    a[i][j][k][2] * values[0][0][1] +
    # ... +
    wrk[i][j][k]

    ss = (s0 * a[i][j][k][3] - values[0][0][0]) * bnd[i][j][k]
    
    # Result of stencil computation
    values[0][0][0] + OMEGA * ss
end

condition = (updated_p[0].preduce(:+) - updated_p[-1].preduce(:+)) > 100

result = Ikra::IterativeComputation.new(
    updates: {p: update_p},
    while: condition)

# Start execution
# Access most recent result with `[0]` or `latest`
result[:p].latest[0]
```
