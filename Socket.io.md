<h1>🔌 Socket.IO: Реальний час у ProgressHub</h1><p><code>Socket.IO</code><span style="color: #96dac5"> забезпечує функціональність у <strong>реальному часі</strong> для платформи ProgressHub — зокрема, для автоматичного оновлення статусу задач, сповіщень про зміни, командної роботи без перезавантаження сторінки.</span></p><div data-type="horizontalRule"><hr></div><h2>🎯 Мета інтеграції</h2><ul><li><p>🔄 Миттєве оновлення прогресу командного проєкту</p></li><li><p>👥 Синхронізація дій між користувачами (напр. додавання задачі — видно всім)</p></li><li><p>🔔 Відображення сповіщень (on change / new activity)</p></li></ul><div data-type="horizontalRule"><hr></div><h2>🧱 Архітектура</h2><h3>Серверна частина: NestJS + WebSocket Gateway</h3><pre><code>// socket.gateway.ts (NestJS)
@WebSocketGateway({ cors: true })
export class TasksGateway {
  @WebSocketServer()
  server: Server;

  @SubscribeMessage('update-task')
  handleTaskUpdate(@MessageBody() data: TaskDto) {
    this.server.emit('task-updated', data); // надсилає всім клієнтам
  }
}</code></pre><p>⚙️ У NestJS потрібно підключити <code>WebSocketModule</code> або використовувати інтерфейс Gateway.</p><div data-type="horizontalRule"><hr></div><h3>Клієнтська частина: Next.js + socket.io-client</h3><pre><code>pnpm add socket.io-client </code></pre><pre><code>// hooks/useSocket.ts
import { useEffect, useRef } from 'react';
import { io } from 'socket.io-client';

const socket = io(process.env.NEXT_PUBLIC_SOCKET_URL ?? 'http://localhost:3001');

export function useTaskSocket(onUpdate: (data: any) =&gt; void) {
  useEffect(() =&gt; {
    socket.on('task-updated', onUpdate);
    return () =&gt; {
      socket.off('task-updated', onUpdate);
    };
  }, [onUpdate]);

  return {
    emitTaskUpdate: (data: any) =&gt; socket.emit('update-task', data),
  };
}</code></pre><div data-type="horizontalRule"><hr></div><h2>✅ Приклад використання</h2><pre><code>import { useTaskSocket } from '@/hooks/useSocket';

function TaskComponent() {
  const { emitTaskUpdate } = useTaskSocket((data) =&gt; {
    console.log('Отримано оновлення задачі:', data);
    // оновити UI
  });

  const handleUpdate = () =&gt; {
    emitTaskUpdate({ id: '123', status: 'done' });
  };

  return &lt;button onClick={handleUpdate}&gt;Завершити задачу&lt;/button&gt;;
}</code></pre><div data-type="horizontalRule"><hr></div><h2>📦 .env приклад</h2><pre><code>NEXT_PUBLIC_SOCKET_URL=http://localhost:3001</code></pre><div data-type="horizontalRule"><hr></div><h2>🛡 Безпека та обмеження</h2><ul><li><p>🔐 При роботі з автентифікованими користувачами — передавайте токени у <code>auth</code> параметрах підключення або через middleware на сервері</p></li><li><p>📛 Уникайте емісії «всім підряд» — по можливості використовуйте <code>rooms</code> або <code>user-targeted</code> повідомлення</p></li></ul><div data-type="horizontalRule"><hr></div><h2>📚 Посилання</h2><ul><li><p><a target="" rel="noopener noreferrer nofollow" class="link" href="https://socket.io/docs/v4/client-api/">Socket.IO (client) docs</a></p></li><li><p><a target="_blank" rel="noopener noreferrer nofollow" class="link" href="https://docs.nestjs.com/websockets/gateways">NestJS WebSockets</a></p></li><li><p><a target="_new" rel="noopener" class="link" href="https://github.com/vercel/next.js/tree/canary/examples/with-socket.io">Socket.IO with Next.js Example</a></p></li></ul><p></p>