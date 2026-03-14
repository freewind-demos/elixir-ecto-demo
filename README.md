# Elixir Ecto 示例

Ecto 是 Elixir 的数据库查询和映射库。

```elixir
# 定义 Schema
defmodule User do
  use Ecto.Schema

  schema "users" do
    field :name, :string
    field :age, :integer
  end
end

# 使用 Repo
alias MyApp.Repo

# 查询
users = Repo.all(User)
```

## 启动

```bash
mix new my_app
cd my_app
mix deps.get
```
