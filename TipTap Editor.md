<h1>✍️ Tiptap Editor</h1><p><strong>Tiptap Editor</strong> — це розширюваний WYSIWYG-редактор для Rich Text-контенту, який використовується в <code>ProgressHub</code> для створення і редагування опису проєктів, оновлень, нотаток тощо.</p><div data-type="horizontalRule"><hr></div><h2>🔧 Що реалізовано</h2><ul><li><p>Інтеграція редактора Tiptap у формі створення/редагування проєкту</p></li><li><p>Підтримка базового форматування:</p><ul><li><p>Жирний, курсив</p></li><li><p>Заголовки (H1–H3)</p></li><li><p>Списки (нумеровані, марковані)</p></li><li><p>Блоки коду</p></li></ul></li><li><p>Автоматичне збереження або обробка вмісту редактора</p></li></ul><div data-type="horizontalRule"><hr></div><h2>📦 Встановлення залежностей</h2><p><em>Можна також додати <mark data-color="#8086dc" style="background-color: #8086dc; color: inherit">розширення</mark>: </em><code>@tiptap/extension-code-block</code><em>, </em><code>@tiptap/extension-image</code><em> тощо за потреби.</em></p><pre><code>pnpm add @tiptap/react @tiptap/starter-kit </code></pre><div data-type="horizontalRule"><hr></div><h2>🧱 Компонент редактора</h2><pre><code>// components/RichTextEditor.tsx
'use client';

import { EditorContent, useEditor } from '@tiptap/react';
import StarterKit from '@tiptap/starter-kit';

export function RichTextEditor({ content, onChange }) {
  const editor = useEditor({
    extensions: [StarterKit],
    content,
    onUpdate: ({ editor }) =&gt; {
      onChange(editor.getHTML());
    },
  });

  return (
    &lt;div className="border p-2 rounded"&gt;
      &lt;EditorContent editor={editor} /&gt;
    &lt;/div&gt;
  );
}</code></pre><div data-type="horizontalRule"><hr></div><h2>📥 Використання редактора у формі</h2><pre><code>import { RichTextEditor } from '@/components/RichTextEditor';

export default function ProjectForm() {
  const [content, setContent] = useState('&lt;p&gt;Опис проєкту...&lt;/p&gt;');

  return (
    &lt;form&gt;
      &lt;label&gt;Опис:&lt;/label&gt;
      &lt;RichTextEditor content={content} onChange={setContent} /&gt;
      &lt;button type="submit"&gt;Зберегти&lt;/button&gt;
    &lt;/form&gt;
  );
}</code></pre><div data-type="horizontalRule"><hr></div><h2>🎯 Переваги Tiptap</h2><table style="min-width: 50px"><colgroup><col style="min-width: 25px"><col style="min-width: 25px"></colgroup><tbody><tr><td colspan="1" rowspan="1"><p>Особливість</p></td><td colspan="1" rowspan="1"><p>Опис</p></td></tr><tr><td colspan="1" rowspan="1"><p>Modular</p></td><td colspan="1" rowspan="1"><p>Редактор легко розширити або модифікувати</p></td></tr><tr><td colspan="1" rowspan="1"><p>React-ready</p></td><td colspan="1" rowspan="1"><p>Ідеально працює з Next.js та React</p></td></tr><tr><td colspan="1" rowspan="1"><p>Зручне API</p></td><td colspan="1" rowspan="1"><p>Простий доступ до <code>HTML</code>, <code>JSON</code>, або <code>Plain Text</code></p></td></tr><tr><td colspan="1" rowspan="1"><p>Безпека</p></td><td colspan="1" rowspan="1"><p>Контент легко очищати від XSS при збереженні</p></td></tr></tbody></table><div data-type="horizontalRule"><hr></div><h2>⚠️ Зауваження</h2><ul><li><p>Tiptap використовує внутрішній стан редактора, тому <strong>не оновлює зовнішній </strong><code>content</code><strong> після першого рендера</strong>.</p></li><li><p>При збереженні вмісту до бази даних використовуйте <code>editor.getHTML()</code> або <code>editor.getJSON()</code>.</p></li></ul><div data-type="horizontalRule"><hr></div><h2>📚 Корисні посилання</h2><ul><li><p><a target="_new" rel="noopener" class="link" href="https://tiptap.dev">Офіційна документація Tiptap</a></p></li><li><p>Starter Kit</p></li><li><p>Editor Options</p></li></ul><p></p>