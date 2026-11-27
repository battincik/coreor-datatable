# DataTable API

## `<EnterpriseGrid<T>>`

Each row needs a stable, unique `id: string | number`.

| Prop | Description |
| --- | --- |
| `data: T[]` | Current rows, or the active server page in `serverMode`. |
| `columns: GridColumn<T>[]` | Typed fields. Can change at runtime. |
| `onDataChange?: (rows:T[]) => void` | Controlled editing, deletion, undo and redo. Omitting it makes the grid read-only. |
| `title?: string` | Accessible grid label. The visual `grid-title` header is no longer rendered. |
| `height?: number` | Fixed table-body height in pixels. Defaults to `420`. |
| `minHeight?: number` | Minimum body height, especially useful with `fitViewport`. |
| `maxHeight?: number` | Maximum body height. |
| `fitViewport?: boolean` | Fits the table body to the browser viewport. |
| `viewportOffset?: number` | Space reserved outside the table when `fitViewport` is enabled. Defaults to `280`. |
| `internalScroll?: boolean` | Enables/disables vertical scrolling inside the table body. Defaults to `true`. |
| `emptyState?: GridEmptyStateOptions` | Customize the empty message, filtered message and clear-filter action. |
| `refresh?: GridRefreshOptions` | Optional refresh button. The consumer owns the actual fetch/reload logic. |
| `pagination?: false \| { initialPageSize?, pageSizeOptions?, state?, onChange? }` | Client pagination or disabled when `false`. |
| `serverMode?: boolean` | Sorting, filtering and pagination delegated to your API. |
| `totalRows?: number` | Total matching count when using `serverMode`. |
| `onQueryChange?: (query: GridQuery) => void` | New search, sort, filter and page parameters. |
| `onExportRequest?: (request: GridExportRequest) => Promise<Blob \| string \| void>` | Server export callback for all matching or selected rows. |
| `filename?: string` | CSV download filename. |

### Empty states

```tsx
<EnterpriseGrid
  data={rows}
  columns={columns}
  emptyState={{
    message: 'Henüz kayıt yok.',
    filteredMessage: 'Filtrelerinize uygun kayıt bulunamadı.',
    clearFiltersLabel: 'Filtreleri temizle',
    showClearFilters: true,
  }}
/>
```

All options are optional and also work with `EnterpriseGridWithDrawer`. The clear action appears only for empty filtered results, not while loading or on a genuinely empty, unfiltered grid. Search counts as a filter; a sort, page change or open filter panel alone does not. The action clears search and column filters and returns to page one without resetting sorting, column visibility, pinning, density or selected rows. Set `showClearFilters: false` to hide it. For consumer-owned filters, set `hasExternalFilters` and provide `onClearExternalFilters`; if active external filters cannot be cleared, no clear action is shown.

### Refresh

The grid only renders and manages the refresh button state. Your application decides what refreshing means.

```tsx
<EnterpriseGrid
  data={rows}
  columns={columns}
  refresh={{
    label: 'Verileri yenile',
    onRefresh: async () => {
      const next = await fetchRows()
      setRows(next)
    },
  }}
/>
```

`GridRefreshOptions` supports:

- `onRefresh: () => void | Promise<void>` — required consumer callback.
- `loading?: boolean` — controlled loading state from your application.
- `disabled?: boolean` — force-disable the button.
- `disableWhileRefreshing?: boolean` — defaults to `true`; async callbacks are disabled while pending.
- `label?: string` — accessible label/title for the refresh button.

The refresh control appears between the reset control and undo/redo, separated by vertical dividers.

### Height and internal scrolling

```tsx
<EnterpriseGrid
  data={rows}
  columns={columns}
  fitViewport
  minHeight={260}
  maxHeight={560}
  viewportOffset={320}
  internalScroll
/>
```

Use a fixed `height` for predictable layouts or `fitViewport` when the table should fill the remaining browser space. `internalScroll` keeps vertical scrolling inside the data body so the surrounding page does not need to grow with large result sets.

`GridQuery` is `{ search, sorting, filters, pageIndex, pageSize }`. In server mode, only the active page is provided in `data`, while selected row IDs persist across pages. Your API must sort/filter raw values with the same semantics as the column type. The server export callback handles rows not loaded in the browser.

## Columns

```tsx
const columns: GridColumn<MyRow>[] = [{
  key: 'amount', title: 'Amount', kind: 'price', width: 160,
  editable: true, aggregate: 'sum',
  cellOptions: { currency: 'TRY', locale: 'tr-TR' },
}]
```

`kind` controls rendering, filter and editor behavior. `options` provides choices for select, tags, country and color; `cellOptions` configures status labels, currency, relative refresh, rating and display. `aggregate` supports sum/average on numeric types.

| Kinds | Raw value |
| --- | --- |
| `text`, `select`, `email`, `phone`, `status`, `country`, `url`, `color` | string |
| `number`, `progress`, `price`, `duration`, `fileSize`, `rating` | number (seconds for duration; bytes for file size) |
| `date` | `YYYY-MM-DD` string |
| `timestamp` | ISO string, Date or Unix time (seconds/milliseconds) |
| `tags` | string[] |
| `boolean` | boolean |
| `trend` | `{ points: number[]; change?: number }` |

Timestamp formats: `t`, `T`, `d`, `D`, `f`, `F`, `s`, `S`, `R` (relative). Relative values refresh on a configured interval; focus or hover shows the exact date. See [the Turkish guide](GRID_GUIDE_TR.md) for detailed filters, editors, pagination and export behavior.

## Integration notes

- Add `'use client'` above a Next.js component that renders the grid. Import the CSS once at the application root.
- Keep `data` and `columns` references stable when possible. Use `onDataChange` for edits.
- For server integrations, debounce requests as appropriate and ignore stale responses.
- CSV sanitizes formula-like prefixes, escapes quoted fields, and includes a UTF-8 BOM.
- Client virtualization limits DOM nodes, while client sorting and filtering still process all loaded rows. Use `serverMode` for very large data sets.
