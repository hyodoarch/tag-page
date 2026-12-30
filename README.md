# @quartz-community/tag-page

> **移転のお知らせ / Development has moved**
>
> [tag-page の開発・保守先](https://github.com/hyodoarch/Quartz5Plugins/tree/main/plugins/tag-page) ・ [導入方法と設定例](https://github.com/hyodoarch/Quartz5Plugins/blob/main/docs/plugins/tag-page.md)
>
> 今後の更新は [hyodoarch/Quartz5Plugins](https://github.com/hyodoarch/Quartz5Plugins) で行います。既存の設定は表示位置やオプションを残し、取得元を変更してください。以下は移転前の記録です。
>
> For updates, use the plugin linked above. This repository preserves the earlier code and history.

Renders tag pages showing all content tagged with a specific tag. Automatically generates virtual pages for all tags found across content.

## Installation

```bash
npx quartz plugin add github:quartz-community/tag-page
```

## Usage

```yaml title="quartz.config.yaml"
plugins:
  - source: github:quartz-community/tag-page
    enabled: true
```

For advanced use cases, you can override in TypeScript:

```ts title="quartz.ts (override)"
import * as ExternalPlugin from "./.quartz/plugins";

ExternalPlugin.TagPage({
  numPages: 10,
  prefixTags: false,
});
```

## Configuration

| Option       | Type      | Default     | Description                                                                     |
| ------------ | --------- | ----------- | ------------------------------------------------------------------------------- |
| `sort`       | `SortFn`  | `undefined` | A function to sort the pages with the tag.                                      |
| `numPages`   | `number`  | `undefined` | The number of pages to show per tag page.                                       |
| `prefixTags` | `boolean` | `false`     | Whether to prefix generated tag page titles with "Tag: " (e.g. "Tag: recipes"). |

## Documentation

See the [Quartz documentation](https://quartz.jzhao.xyz/plugins/TagPage) for more information.

## License

MIT
