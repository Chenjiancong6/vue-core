<template>
  <div class="markdown-text">
    <div v-if="isPlain" class="markdown-text__plain">{{ source }}</div>
    <template v-else>
      <div v-for="(block, index) in blocks" :key="index" class="markdown-text__block">
        <p v-if="block.type === 'paragraph'">{{ block.text }}</p>

        <pre v-else-if="block.type === 'code'"><code :class="block.lang ? `language-${block.lang}` : ''">{{ block.text }}</code></pre>

        <table v-else-if="block.type === 'table'">
          <thead>
            <tr>
              <th v-for="(cell, i) in block.header" :key="i">{{ cell }}</th>
            </tr>
          </thead>
          <tbody>
            <tr v-for="(row, ri) in block.rows" :key="ri">
              <td v-for="(cell, ci) in row" :key="ci">{{ cell }}</td>
            </tr>
          </tbody>
        </table>

        <component :is="`h${block.level}`" v-else-if="block.type === 'heading'">{{ block.text }}</component>

        <NestedList v-else-if="block.type === 'list'" :items="block.children" />

        <blockquote v-else-if="block.type === 'quote'"><p>{{ block.text }}</p></blockquote>
      </div>
    </template>
  </div>
</template>

<script setup lang="ts">
import { computed, defineComponent, h, type PropType, type VNode } from 'vue';

interface Props {
  source: string | null;
}

const props = defineProps<Props>();

type Block =
  | { type: 'paragraph'; text: string }
  | { type: 'code'; lang: string; text: string }
  | { type: 'table'; header: string[]; rows: string[][] }
  | { type: 'heading'; level: number; text: string }
  | { type: 'list'; children: ListNode[] }
  | { type: 'quote'; text: string };

interface ListItem {
  text: string;
  ordered: boolean;
  indent: number;
}

interface ListNode {
  text: string;
  ordered: boolean;
  children: ListNode[];
}

/**
 * 解析 GFM 风格表格，返回表头、数据行和结束索引
 */
function parseTable(lines: string[], index: number) {
  const headerLine = lines[index]?.trim();
  const separatorLine = lines[index + 1]?.trim();
  if (!headerLine || !separatorLine || !headerLine.includes('|') || !separatorLine.includes('|')) {
    return null;
  }

  const splitCells = (line: string) =>
    line
      .replace(/^\||\|$/g, '')
      .split('|')
      .map((cell) => cell.trim());

  const separatorCells = splitCells(separatorLine);
  const isSeparator =
    separatorCells.length > 0 &&
    separatorCells.every((cell) => /^:?-{3,}:?$/.test(cell));
  if (!isSeparator) return null;

  const header = splitCells(headerLine);
  if (header.length !== separatorCells.length) return null;

  const rows: string[][] = [];
  let next = index + 2;
  while (next < lines.length) {
    const line = lines[next]?.trim();
    if (!line || !line.includes('|')) break;
    rows.push(splitCells(line));
    next++;
  }

  return { header, rows, nextIndex: next };
}

/**
 * 根据缩进将列表项构建成嵌套树结构
 */
function buildListTree(items: ListItem[]): ListNode[] {
  const root: ListNode[] = [];
  const stack: { indent: number; children: ListNode[] }[] = [{ indent: -1, children: root }];

  for (const item of items) {
    const node: ListNode = { text: item.text, ordered: item.ordered, children: [] };
    while (stack.length > 1 && stack[stack.length - 1].indent >= item.indent) {
      stack.pop();
    }
    stack[stack.length - 1].children.push(node);
    stack.push({ indent: item.indent, children: node.children });
  }

  return root;
}

/**
 * 渲染嵌套列表，按相邻同类型（有序/无序）分组
 */
function renderLists(items: ListNode[]): VNode[] {
  const groups: { ordered: boolean; items: ListNode[] }[] = [];
  for (const item of items) {
    const last = groups[groups.length - 1];
    if (last && last.ordered === item.ordered) {
      last.items.push(item);
    } else {
      groups.push({ ordered: item.ordered, items: [item] });
    }
  }

  return groups.map((group) =>
    h(
      group.ordered ? 'ol' : 'ul',
      group.items.map((item) =>
        h('li', [item.text, item.children.length ? renderLists(item.children) : null])
      )
    )
  );
}

const NestedList = defineComponent({
  name: 'NestedList',
  props: {
    items: { type: Array as PropType<ListNode[]>, required: true }
  },
  setup(props) {
    return () => renderLists(props.items);
  }
});

/**
 * 按行解析内容，识别每个块（block）的类型
 */
function parseBlocks(content: string): Block[] {
  const lines = content.split('\n');
  const blocks: Block[] = [];
  let paragraph: string[] = [];

  const flushParagraph = () => {
    if (paragraph.length) {
      blocks.push({ type: 'paragraph', text: paragraph.join(' ') });
      paragraph = [];
    }
  };

  let i = 0;
  while (i < lines.length) {
    const line = lines[i];
    const trimmed = line.trim();

    // 空行：flush 当前段落/列表
    if (!trimmed) {
      flushParagraph();
      i++;
      continue;
    }

    // 代码块
    if (trimmed.startsWith('```')) {
      flushParagraph();
      const lang = trimmed.slice(3).trim();
      const codeLines: string[] = [];
      i++;
      while (i < lines.length && !lines[i].trim().startsWith('```')) {
        codeLines.push(lines[i]);
        i++;
      }
      if (i < lines.length) i++;
      blocks.push({ type: 'code', lang, text: codeLines.join('\n') });
      continue;
    }

    // 表格
    const table = parseTable(lines, i);
    if (table) {
      flushParagraph();
      blocks.push({ type: 'table', header: table.header, rows: table.rows });
      i = table.nextIndex;
      continue;
    }

    // 标题
    const headingMatch = trimmed.match(/^(#{1,6})\s+(.+)$/);
    if (headingMatch) {
      flushParagraph();
      blocks.push({
        type: 'heading',
        level: headingMatch[1].length,
        text: headingMatch[2].trim().replace(/\s+#+\s*$/, '')
      });
      i++;
      continue;
    }

    // 无序列表 / 有序列表
    if (/^\s*[-*]\s+(.+)$/.test(line) || /^\s*\d+[.)]\s+(.+)$/.test(line)) {
      flushParagraph();
      const listItems: ListItem[] = [];
      while (i < lines.length) {
        const l = lines[i];
        if (!l.trim()) break;
        const ulMatch = l.match(/^(\s*)[-*]\s+(.+)$/);
        const olMatch = l.match(/^(\s*)\d+[.)]\s+(.+)$/);
        if (ulMatch) {
          listItems.push({ text: ulMatch[2].trim(), ordered: false, indent: ulMatch[1].length });
          i++;
        } else if (olMatch) {
          listItems.push({ text: olMatch[2].trim(), ordered: true, indent: olMatch[1].length });
          i++;
        } else {
          break;
        }
      }
      blocks.push({ type: 'list', children: buildListTree(listItems) });
      continue;
    }

    // 引用
    if (/^\s*>\s?(.+)$/.test(line)) {
      flushParagraph();
      const quoteLines: string[] = [];
      while (i < lines.length) {
        const m = lines[i].match(/^\s*>\s?(.+)$/);
        if (!m) break;
        quoteLines.push(m[1].trim());
        i++;
      }
      blocks.push({ type: 'quote', text: quoteLines.join('\n') });
      continue;
    }

    // 其它所有行：累积进段落
    paragraph.push(trimmed);
    i++;
  }

  flushParagraph();
  return blocks;
}

const blocks = computed(() => parseBlocks(props.source ?? ''));
const isPlain = computed(() => blocks.value.every((block) => block.type === 'paragraph'));
</script>

<style lang="less" scoped>
.markdown-text {
  width: 100%;
}

.markdown-text__plain {
  white-space: pre-wrap;
  word-break: break-word;
}

.markdown-text__block {
  :deep(p) {
    margin: 8px 0;
  }

  :deep(pre) {
    margin: 8px 0;
    padding: 12px;
    background: #f6f8fa;
    border-radius: 6px;
    overflow-x: auto;

    code {
      padding: 0;
      background: transparent;
      border-radius: 0;
      font-family: Consolas, Monaco, 'Courier New', monospace;
      font-size: 13px;
    }
  }

  :deep(table) {
    border-collapse: collapse;
    margin: 8px 0;

    th,
    td {
      border: 1px solid #e1e4e8;
      padding: 6px 12px;
    }

    th {
      background: #f6f8fa;
      font-weight: 600;
    }
  }

  :deep(blockquote) {
    margin: 8px 0;
    padding: 4px 12px;
    border-left: 3px solid #e1e4e8;
    color: #666;

    p {
      white-space: pre-wrap;
    }
  }

  :deep(h1),
  :deep(h2),
  :deep(h3),
  :deep(h4),
  :deep(h5),
  :deep(h6) {
    margin: 12px 0 8px;
    font-weight: 600;
  }

  :deep(ul),
  :deep(ol) {
    margin: 8px 0;
    padding-left: 24px;
  }

  :deep(ul) {
    list-style-type: disc;
  }

  :deep(ul ul) {
    list-style-type: circle;
  }

  :deep(ul ul ul) {
    list-style-type: square;
  }

  :deep(ol) {
    list-style-type: decimal;
  }

  :deep(ol ol) {
    list-style-type: lower-alpha;
  }

  :deep(li) {
    margin: 4px 0;
  }
}
</style>
