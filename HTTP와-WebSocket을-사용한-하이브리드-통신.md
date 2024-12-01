<html>
<body>
<!--StartFragment--><h2>📄 HTTP와 WebSocket을 사용한 하이브리드 통신</h2>
<ul>
<li>HTTP와 WebSocket을 하이브리드 한 통신 방법 사용 배경을 설명합니다.</li>
<li>하이브리트 통신 방법을 사용함으로서 얻은 성과에 대해 설명합니다.</li>
</ul>
<h2>🧩 <strong>배경 및 필요성</strong></h2>
<h3><strong>실시간 서비스의 필요성과 구현</strong></h3>
<p><strong>ASK-IT</strong> 서비스는 <strong>실시간성</strong>이 핵심인 서비스로, 다음과 같은 요구사항을 만족해야 합니다:</p>
<p><strong>실시간 데이터 반영</strong></p>
<ul>
<li><strong>질문과 답변의 생성, 수정, 삭제</strong> 작업이 즉시 다른 사용자의 화면에 반영되어야 합니다.</li>
<li><strong>'좋아요' 상태 반영:</strong> 특정 사용자가 '좋아요'를 누를 경우, 다른 사용자 화면에서도 실시간으로 변경사항이 표시되어야 합니다.</li>
</ul>
<p><strong>실시간 채팅 기능</strong></p>
<ul>
<li>세션에 참여 중인 사용자들 간의 원활한 의사소통을 위해 <strong>실시간 채팅</strong>이 가능해야 합니다.</li>
</ul>
<p>이러한 실시간성을 구현하기 위해 <strong>WebSocket 기술</strong>을 사용합니다.</p>
<h3>Websocket서버의 부하 줄이기</h3>
<p><strong>웹소켓 서버</strong>는 <strong>고정 연결비용</strong>이 발생합니다. 만약 모든 <strong>CRUD 작업을 처리하며 부하가 발생</strong>할 수 있습니다.</p>
<p>따라서 <strong>데이터의 CRUD 요청 처리는 HTTP</strong>를 통해 처리하며 <strong>Websocket에서는 변경된 데이터의 알림 및 전송</strong>만을 처리합니다.</p>
<p>위와 같은 HTTP와 WebSocket의 <strong>하이브리드 통신 방법</strong>을 통해 Websocket은 필요하지 않은 요청-응답의 오버헤드를 줄여 <strong>네트워크의 효율을 높일 수 있습니다</strong>.</p>
<h2>🔍 <strong>기술적 분석 및 비교</strong></h2>

  | Polling | SSE | WebSocket
-- | -- | -- | --
통신 방식 | 주기적으로 클라이언트가 서버에 요청 | 서버 → 클라이언트 단방향 통신 | 서버 ↔ 클라이언트 양방향 통신
장점 | HTTP 프로토콜을 통해 구현 가능하며 간단 | - HTTP 프로토콜을 사용해 구현 가능 |  


<ul>
<li>자동 재연결 | - 높은 실시간성</li>
<li>양방향 통신</li>
<li>한번의 연결로 데이터를 계속 주고 받을 수 있음 |
| 단점 | - 불필요한 리소스 및 트래픽 소모</li>
<li>실시간성의 부족 | - 단방향 통신의 한계</li>
<li>고정적인 연결 유지비용 발생 | - 고정적인 클라이언트 서버 간 연결 비용 발생</li>
<li>Websocket 프로토콜을 사용해야함 |
| 사용 사례 | 실시간성이 낮은 데이터의 갱신 | 주식 가격 갱신 등의
단순한 단방향 실시간 알림 | 채팅 |</li>
</ul>
<h2>🗺️ 문제 해결 과정</h2>
<h3>1. createEventBroadCaster 함수 정의</h3>
<p>특정 세션에 연결된 클라이언트들에게 이벤트를 전송하는 함수를 만듭니다. 이때 함수를 호출한 클라이언트에게는 알림을 보내지 않습니다.</p>
<pre><code class="language-tsx">private createEventBroadcaster(event: string) {
    return (sessionId: string, token: string, content: Record&lt;any, any&gt;) =&gt; {
      const client = this.tokenToSocketMap.get(token);
      if (client) {
        client.socket.broadcast.to(sessionId).emit(event, content);
      }
    };
  }
</code></pre>
<h3>2. 이벤트 발생 함수 생성</h3>
<p>다른 클라이언트에게 이벤트를 전송하는 함수를 각 기능마다 생성합니다.</p>
<pre><code class="language-json">broadcastNewQuestion = this.createEventBroadcaster(SOCKET_EVENTS.QUESTION_CREATED);
</code></pre>
<h3>3. 이벤트 발생시키기</h3>
<p>특정 컨트롤러에서 호출하여 이벤트를 발생시킵니다.</p>
<pre><code class="language-json">const result = { question: updatedQuestion };
this.socketGateway.broadcastQuestionUpdate(sessionId, token, result);
return result;
</code></pre>
<h2>📈 <strong>결과 및 성과</strong></h2>
<p>HTTP를 통해 데이터의 CRUD 작업을 수행하고, WebSocket을 통해 변경된 데이터만을 다른 클라이언트들에게 전달합니다.</p>
<p>이를 통해 다음과 같은 성과를 얻을 수 있습니다.</p>
<ol>
<li>특정 사용자가 데이터를 업데이트하면, 해당 업데이트 사항이 다른 클라이언트들에게 실시간으로 전달됩니다.</li>
<li>웹소켓과 HTTP 서버의 부하를 모두 줄이며 효율적으로 통신할 수 있습니다.</li>
</ol>
<!-- notionvc: 93912d7b-57cc-4d34-9d15-5005e49340a7 --><!--EndFragment-->
</body>
</html>