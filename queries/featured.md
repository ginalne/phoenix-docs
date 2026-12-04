---
    status: draft
    pageDecoration:
      icon: check
      tree:
        priority: 0
---
# List of Queries

## Blog
>${query[[
  from p = index.contentPages()
  where string.startsWith(p.name, "Blog") and table.includes(p.tags, "Featured")
  select "- [[" .. p.name .. "|" .. p.name .. "]]"
]]}

## Example
>${query[[
  from p = index.contentPages()
  where string.startsWith(p.name, "Example") and table.includes(p.tags, "Featured")
  select "- [[" .. p.name .. "|" .. p.name .. "]]"
]]}

## News
>${query[[
  from p = index.contentPages()
  where string.startsWith(p.name, "News") and table.includes(p.tags, "Featured")
  select "- [[" .. p.name .. "|" .. p.name .. "]]"
]]}
