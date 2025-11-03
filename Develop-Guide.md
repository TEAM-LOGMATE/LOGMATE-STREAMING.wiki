<html>
<body>
<!--StartFragment--><h2>LogProcessor 개발 가이드</h2>
<h3>1. 목적</h3>
<p><code>LogProcessor</code>는 <strong>Streaming Server</strong>에서 로그를 단계별로 처리하기 위한 표준 인터페이스입니다.</p>
<p>모든 로그 처리 과정(AI 분석, 저장, 필터링 등)은 이 인터페이스를 구현한 Processor 형태로 등록되며,</p>
<p><code>order</code> 값에 따라 순차적 또는 병렬적으로 실행됩니다.</p>
<p>이를 통해 <strong>로그 처리 파이프라인을 유연하게 확장</strong>할 수 있습니다.</p>
<p>예를 들어:</p>
<ul>
<li><code>AiAnalysisProcessor</code>: AI 이상 탐지 수행</li>
<li><code>DatabaseSaveProcessor</code>: 로그를 DB에 저장</li>
<li><code>WebhookProcessor</code>: 특정 이벤트 발생 시 외부 전송</li>
</ul>
<hr>
<h3>2. 인터페이스 구조</h3>
<pre><code class="language-java">package com.logmate.streaming.processor;

import com.logmate.streaming.global.log.LogEnvelope;
import reactor.core.publisher.Mono;

/**
 * LogProcessor
 *
 * 로그 처리기의 표준 인터페이스.
 */
public interface LogProcessor {

  int getOrder();
  boolean supports(LogEnvelope env);
  Mono&lt;LogEnvelope&gt; process(LogEnvelope env);
}

</code></pre>
<h3>메서드 설명</h3>

메서드 | 반환 타입 | 설명
-- | -- | --
getOrder() | int | 프로세서의 실행 순서를 지정합니다. 낮을수록 먼저 실행됩니다.
supports(LogEnvelope env) | boolean | 해당 로그가 이 Processor의 처리 대상인지 여부를 판단합니다.
process(LogEnvelope env) | Mono<LogEnvelope> | 실제 로그를 처리하고 결과를 반환합니다. Reactive Stream 기반으로 비동기 처리를 지원합니다.


<hr>
<h3>3. 구현 순서</h3>
<ol>
<li>
<p><strong>Processor 클래스 생성</strong></p>
<ul>
<li>예: <code>AiLogProcessor</code>, <code>DatabaseLogProcessor</code>, <code>WebhookProcessor</code></li>
</ul>
</li>
<li>
<p><strong>LogProcessor 인터페이스 구현</strong></p>
<pre><code class="language-java">@Component
public class AiLogProcessor implements LogProcessor {
    @Override
    public int getOrder() {
        return 100; // 낮을수록 먼저 실행됨
    }

    @Override
    public boolean supports(LogEnvelope env) {
        return env.getType().equals(&quot;AI_ANALYSIS&quot;);
    }

    @Override
    public Mono&lt;LogEnvelope&gt; process(LogEnvelope env) {
        // AI 분석 로직 수행
        return Mono.just(env);
    }
}

</code></pre>
</li>
<li>
<p><strong><code>LogProcessorRegistry</code>에 Bean 등록</strong></p>
<ul>
<li>Spring Bean 으로 등록되면 자동으로 파이프라인에서 인식됩니다.</li>
<li>Processor 간의 실행 순서는 <code>getOrder()</code> 값으로 제어합니다.</li>
</ul>
</li>
<li>
<p><strong>테스트 및 검증</strong></p>
<ul>
<li>
<p>다양한 로그 타입(<code>LogEnvelope</code>)으로 테스트하여</p>
<p><code>supports()</code> 조건이 정상적으로 분기되는지 확인하세요.</p>
</li>
<li>
<p>Reactive Stream 체인 내에서 예외가 발생하지 않도록</p>
<p><code>onErrorResume()</code> 등의 에러 처리 전략을 권장합니다.</p>
</li>
</ul>
</li>
</ol>
<hr>
<h3>4. 패키지 위치</h3>
<p><code>com.logmate.streaming.processor.impl</code></p>
<hr>
<h3>5. 팁</h3>
<ul>
<li><strong>병렬 실행 제어</strong>: 동일한 <code>order</code> 값을 가진 Processor들은 병렬로 실행됩니다.</li>
<li><strong>예외 처리</strong>: <code>Mono</code> 체인 내부에서는 반드시 예외를 캐치하거나 <code>.onErrorResume()</code>으로 복구하세요.</li>
<li><strong>상태 변경 금지</strong>: Processor는 무상태(stateless)로 설계하는 것이 권장됩니다.</li>
<li><strong>유연한 확장성</strong>: 신규 Processor 추가만으로 파이프라인 로직을 수정하지 않고 기능을 확장할 수 있습니다.</li>
</ul>
<!-- notionvc: 7d81004d-83ab-4696-9d56-56fb51fa9b22 --><!--EndFragment-->
</body>
</html>