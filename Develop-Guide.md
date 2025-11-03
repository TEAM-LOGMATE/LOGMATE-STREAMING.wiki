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

<html>
<body>
<!--StartFragment--><h2 data-start="154" data-end="184">LogStorageService 개발 가이드</h2>
<h3 data-start="186" data-end="197">1. 목적</h3>
<p data-start="198" data-end="287"><code data-start="198" data-end="217">LogStorageService</code>는 <strong data-start="219" data-end="265">Streaming Server의 로그 영속화 계층(Storage Layer)</strong> 을 담당하는 표준 인터페이스입니다.</p>
<p data-start="289" data-end="419">이 인터페이스를 구현함으로써, LogMate 시스템은 <strong data-start="319" data-end="339">저장소 타입에 독립적인 확장성</strong>을 확보합니다.<br data-start="347" data-end="350">
즉, OpenSearch, RDBMS, NoSQL, S3, GCS 등 다양한 저장소로 로그를 손쉽게 저장할 수 있습니다.</p>
<p data-start="421" data-end="510">모든 로그는 <code data-start="428" data-end="441">LogEnvelope</code> 객체 형태로 전달되며,<br data-start="454" data-end="457">
이 객체를 적절한 저장소 모델로 변환하여 <strong data-start="480" data-end="502">안정적이고 내결함적인 로그 영속화</strong>를 수행합니다.</p>
<hr data-start="512" data-end="515">
<h3 data-start="517" data-end="534">2. 인터페이스 구조</h3>
<pre class="overflow-visible!" data-start="535" data-end="780"><div class="contain-inline-size rounded-2xl relative bg-token-sidebar-surface-primary"><div class="sticky top-9"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre! language-java"><span><span><span class="hljs-keyword">package</span></span><span> com.logmate.streaming.storage;

</span><span><span class="hljs-keyword">import</span></span><span> com.logmate.streaming.global.log.LogEnvelope;

<span class="hljs-comment">/**
 * LogStorageService
 *
 * 로그 저장소 연동을 위한 표준 인터페이스.
 */</span>
</span><span><span class="hljs-keyword">public</span></span><span> </span><span><span class="hljs-keyword">interface</span></span><span> </span><span><span class="hljs-title class_">LogStorageService</span></span><span> {
  </span><span><span class="hljs-keyword">void</span></span><span> </span><span><span class="hljs-title function_">storeLogEnvelope</span></span><span><span class="hljs-params">(LogEnvelope env)</span></span><span>;
}
</span></span></code></div></div></pre>
<h4 data-start="782" data-end="793">메서드 설명</h4>
<div class="_tableContainer_1rjym_1"><div tabindex="-1" class="group _tableWrapper_1rjym_13 flex w-fit flex-col-reverse">
메서드 | 반환 타입 | 설명
-- | -- | --
storeLogEnvelope(LogEnvelope env) | void | 표준화된 로그(LogEnvelope)를 외부 저장소에 영속화합니다. 저장 실패 시 예외를 발생시켜 상위 Processor가 예외를 감지하도록 합니다.

</div></div>
<hr data-start="984" data-end="987">
<h3 data-start="989" data-end="1003">3. 구현 순서</h3>
<ol data-start="1005" data-end="2143">
<li data-start="1005" data-end="1162">
<p data-start="1008" data-end="1026"><strong data-start="1008" data-end="1026">새로운 저장소 서비스 구현</strong></p>
<ul data-start="1030" data-end="1162">
<li data-start="1030" data-end="1162">
<p data-start="1032" data-end="1036">예:</p>
<ul data-start="1042" data-end="1162">
<li data-start="1042" data-end="1072">
<p data-start="1044" data-end="1072"><code data-start="1044" data-end="1070">OpenSearchStorageService</code></p>
</li>
<li data-start="1078" data-end="1101">
<p data-start="1080" data-end="1101"><code data-start="1080" data-end="1099">RdbStorageService</code></p>
</li>
<li data-start="1107" data-end="1129">
<p data-start="1109" data-end="1129"><code data-start="1109" data-end="1127">S3StorageService</code></p>
</li>
<li data-start="1135" data-end="1162">
<p data-start="1137" data-end="1162"><code data-start="1137" data-end="1162">LocalFileStorageService</code></p>
</li>
</ul>
</li>
</ul>
</li>
<li data-start="1164" data-end="1749">
<p data-start="1167" data-end="1197"><strong data-start="1167" data-end="1197">LogStorageService 인터페이스 구현</strong></p>
<pre class="overflow-visible!" data-start="1201" data-end="1749"><div class="contain-inline-size rounded-2xl relative bg-token-sidebar-surface-primary"><div class="sticky top-9"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre! language-java"><span><span><span class="hljs-meta">@Service</span></span><span>
</span><span><span class="hljs-keyword">public</span></span><span> </span><span><span class="hljs-keyword">class</span></span><span> </span><span><span class="hljs-title class_">OpenSearchStorageService</span></span><span> </span><span><span class="hljs-keyword">implements</span></span><span> </span><span><span class="hljs-title class_">LogStorageService</span></span><span> {
  
    </span><span><span class="hljs-keyword">private</span></span><span> </span><span><span class="hljs-keyword">final</span></span><span> OpenSearchClient client;

    </span><span><span class="hljs-keyword">public</span></span><span> </span><span><span class="hljs-title function_">OpenSearchStorageService</span></span><span><span class="hljs-params">(OpenSearchClient client)</span></span><span> {
        </span><span><span class="hljs-built_in">this</span></span><span>.client = client;
    }

    </span><span><span class="hljs-meta">@Override</span></span><span>
    </span><span><span class="hljs-keyword">public</span></span><span> </span><span><span class="hljs-keyword">void</span></span><span> </span><span><span class="hljs-title function_">storeLogEnvelope</span></span><span><span class="hljs-params">(LogEnvelope env)</span></span><span> {
        </span><span><span class="hljs-keyword">try</span></span><span> {
            client.index(</span><span><span class="hljs-string">"logmate-index"</span></span><span>, env);
        } </span><span><span class="hljs-keyword">catch</span></span><span> (Exception e) {
            </span><span><span class="hljs-keyword">throw</span></span><span> </span><span><span class="hljs-keyword">new</span></span><span> </span><span><span class="hljs-title class_">LogStorageException</span></span><span>(</span><span><span class="hljs-string">"Failed to store log in OpenSearch"</span></span><span>, e);
        }
    }
}
</span></span></code></div></div></pre>
</li>
<li data-start="1751" data-end="1935">
<p data-start="1754" data-end="1783"><strong data-start="1754" data-end="1783"><code data-start="1756" data-end="1777">LogStorageProcessor</code>에 주입</strong></p>
<pre class="overflow-visible!" data-start="1787" data-end="1935"><div class="contain-inline-size rounded-2xl relative bg-token-sidebar-surface-primary"><div class="sticky top-9"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre! language-java"><span><span><span class="hljs-meta">@Bean</span></span><span>
</span><span><span class="hljs-keyword">public</span></span><span> LogProcessor </span><span><span class="hljs-title function_">storageProcessor</span></span><span><span class="hljs-params">(LogStorageService storage)</span></span><span> {
    </span><span><span class="hljs-keyword">return</span></span><span> </span><span><span class="hljs-keyword">new</span></span><span> </span><span><span class="hljs-title class_">LogStorageProcessor</span></span><span>(storage, </span><span><span class="hljs-number">1</span></span><span>);
}
</span></span></code></div></div></pre>
</li>
<li data-start="1937" data-end="2143">
<p data-start="1940" data-end="1952"><strong data-start="1940" data-end="1952">에러 처리 설계</strong></p>
<ul data-start="1956" data-end="2143">
<li data-start="1956" data-end="2028">
<p data-start="1958" data-end="2028">저장 실패 시 <code data-start="1966" data-end="1984">RuntimeException</code> 또는 커스텀 예외(<code data-start="1995" data-end="2016">LogStorageException</code>)을 발생시킵니다.</p>
</li>
<li data-start="2032" data-end="2143">
<p data-start="2034" data-end="2143">상위 Processor(<code data-start="2047" data-end="2068">LogStorageProcessor</code>)는 이를 감지하고 <code data-start="2079" data-end="2096">onErrorResume()</code> 또는 DLQ(Dead Letter Queue) 전송 로직으로 복구를 수행합니다.</p>
</li>
</ul>
</li>
</ol>
<hr data-start="2145" data-end="2148">
<h3 data-start="2150" data-end="2165">4. 패키지 위치</h3>
<p data-start="2166" data-end="2204"><code data-start="2166" data-end="2202">com.logmate.streaming.storage.impl</code></p>
<p data-start="2206" data-end="2289">(서비스 인터페이스는 <code data-start="2218" data-end="2249">com.logmate.streaming.storage</code>,<br data-start="2250" data-end="2253">
구현체는 <code data-start="2258" data-end="2264">impl</code> 하위 패키지에 위치시키는 것을 권장합니다.)</p><!--EndFragment-->
</body>
</html>


<html>
<body>
<!--StartFragment--><h1 data-start="215" data-end="246">Message I/O 인터페이스 개발 가이드</h1>
<blockquote data-start="247" data-end="353">
<p data-start="249" data-end="353"><strong data-start="249" data-end="262">대상 인터페이스:</strong> <code data-start="263" data-end="276">LogConsumer</code>, <code data-start="278" data-end="291">LogProducer</code>, <code data-start="293" data-end="306">DlqProducer</code><br data-start="306" data-end="309">
<strong data-start="311" data-end="319">패키지:</strong> <code data-start="320" data-end="351">com.logmate.streaming.message</code></p>
</blockquote>
<hr data-start="355" data-end="358">
<h2 data-start="360" data-end="385">1. LogConsumer 개발 가이드</h2>
<h3 data-start="387" data-end="398">1. 목적</h3>
<p data-start="399" data-end="564"><code data-start="399" data-end="412">LogConsumer</code>는 <strong data-start="414" data-end="467">외부 메시지 브로커나 파일 스트림 등 다양한 입력 소스에서 로그를 수신하고 처리하는 역할</strong>을 담당합니다.<br data-start="475" data-end="478">
Kafka, RabbitMQ, 파일 기반 스트림 등 다양한 구현체를 통해 로그 메시지를 <strong data-start="527" data-end="549">수신 → 파싱 → 파이프라인 전달</strong>하는 구조로 동작합니다.</p>
<p data-start="566" data-end="627">실패한 메시지는 DLQ(Dead Letter Queue)로 전송되거나 알림 시스템을 통해 통보될 수 있습니다.</p>
<hr data-start="629" data-end="632">
<h3 data-start="634" data-end="649">2. 인터페이스 구조</h3>
<pre class="overflow-visible!" data-start="650" data-end="726"><div class="contain-inline-size rounded-2xl relative bg-token-sidebar-surface-primary"><div class="sticky top-9"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre! language-java"><span><span><span class="hljs-keyword">public</span></span><span> </span><span><span class="hljs-keyword">interface</span></span><span> </span><span><span class="hljs-title class_">LogConsumer</span></span><span> {
  </span><span><span class="hljs-keyword">void</span></span><span> </span><span><span class="hljs-title function_">consume</span></span><span><span class="hljs-params">(String message)</span></span><span>;
}
</span></span></code></div></div></pre>
<h4 data-start="728" data-end="739">메서드 설명</h4>
<div class="_tableContainer_1rjym_1"><div tabindex="-1" class="group _tableWrapper_1rjym_13 flex w-fit flex-col-reverse">
메서드 | 반환 타입 | 설명
-- | -- | --
consume(String message) | void | 외부 소스로부터 전달받은 원시 로그 메시지를 수신하고 처리합니다.

</div></div>
<hr data-start="3837" data-end="3840">
<h3 data-start="3842" data-end="3854">3. 구현 순서</h3>
<ol data-start="3855" data-end="4485">
<li data-start="3855" data-end="3963">
<p data-start="3858" data-end="3872"><strong data-start="3858" data-end="3872">DLQ 브로커 설정</strong></p>
<ul data-start="3876" data-end="3963">
<li data-start="3876" data-end="3918">
<p data-start="3878" data-end="3918">Kafka 사용 시 별도 DLQ 토픽(<code data-start="3899" data-end="3912">logmate-dlq</code>) 생성</p>
</li>
<li data-start="3922" data-end="3963">
<p data-start="3924" data-end="3963">메시지 포맷에 예외 요약 포함 (<code data-start="3942" data-end="3962">cause.getMessage()</code>)</p>
</li>
</ul>
</li>
<li data-start="3965" data-end="4389">
<p data-start="3968" data-end="3986"><strong data-start="3968" data-end="3986">DlqProducer 구현</strong></p>
<pre class="overflow-visible!" data-start="3990" data-end="4389"><div class="contain-inline-size rounded-2xl relative bg-token-sidebar-surface-primary"><div class="sticky top-9"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre! language-java"><span><span><span class="hljs-meta">@Component</span></span><span>
</span><span><span class="hljs-keyword">public</span></span><span> </span><span><span class="hljs-keyword">class</span></span><span> </span><span><span class="hljs-title class_">KafkaDlqProducer</span></span><span> </span><span><span class="hljs-keyword">implements</span></span><span> </span><span><span class="hljs-title class_">DlqProducer</span></span><span> {
    </span><span><span class="hljs-keyword">private</span></span><span> </span><span><span class="hljs-keyword">final</span></span><span> KafkaTemplate&lt;String, String&gt; kafkaTemplate;

    </span><span><span class="hljs-meta">@Override</span></span><span>
    </span><span><span class="hljs-keyword">public</span></span><span> </span><span><span class="hljs-keyword">void</span></span><span> </span><span><span class="hljs-title function_">send</span></span><span><span class="hljs-params">(String key, String message, Throwable cause)</span></span><span> {
        </span><span><span class="hljs-type">String</span></span><span> </span><span><span class="hljs-variable">payload</span></span><span> </span><span><span class="hljs-operator">=</span></span><span> </span><span><span class="hljs-string">"[DLQ] "</span></span><span> + message + </span><span><span class="hljs-string">" :: cause="</span></span><span> + cause.getMessage();
        kafkaTemplate.send(</span><span><span class="hljs-string">"logmate-dlq"</span></span><span>, key, payload);
    }
}
</span></span></code></div></div></pre>
</li>
<li data-start="4391" data-end="4485">
<p data-start="4394" data-end="4400"><strong data-start="4394" data-end="4400">통합</strong></p>
<ul data-start="4404" data-end="4485">
<li data-start="4404" data-end="4455">
<p data-start="4406" data-end="4455"><code data-start="4406" data-end="4419">LogConsumer</code> 또는 <code data-start="4423" data-end="4437">LogProcessor</code> 내부에서 에러 발생 시 호출</p>
</li>
<li data-start="4459" data-end="4485">
<p data-start="4461" data-end="4485">DLQ 전송 실패 자체도 별도 로깅 처리</p>
</li>
</ul>
</li>
</ol>
<hr data-start="4487" data-end="4490">
<h3 data-start="4492" data-end="4505">4. 패키지 위치</h3>
<p data-start="4506" data-end="4546"><code data-start="4506" data-end="4546">com.logmate.streaming.message.dlq.impl</code></p>
<hr data-start="4548" data-end="4551">
<h3 data-start="4553" data-end="4561">5. 팁</h3>
<ul data-start="4562" data-end="4782">
<li data-start="4562" data-end="4653">
<p data-start="4564" data-end="4583"><strong data-start="4564" data-end="4581">DLQ 메시지 포맷 통일</strong></p>
<ul data-start="4586" data-end="4653">
<li data-start="4586" data-end="4653">
<p data-start="4588" data-end="4653"><code data-start="4588" data-end="4599">timestamp</code>, <code data-start="4601" data-end="4616">originalTopic</code>, <code data-start="4618" data-end="4632">errorMessage</code>, <code data-start="4634" data-end="4646">stackTrace</code> 등 포함</p>
</li>
</ul>
</li>
<li data-start="4654" data-end="4707">
<p data-start="4656" data-end="4666"><strong data-start="4656" data-end="4664">모니터링</strong></p>
<ul data-start="4669" data-end="4707">
<li data-start="4669" data-end="4707">
<p data-start="4671" data-end="4707">DLQ 메시지 개수를 지표로 수집하여 장애 감지 트리거로 활용</p>
</li>
</ul>
</li>
<li data-start="4708" data-end="4782">
<p data-start="4710" data-end="4723"><strong data-start="4710" data-end="4721">운영 시나리오</strong></p>
<ul data-start="4726" data-end="4782">
<li data-start="4726" data-end="4782">
<p data-start="4728" data-end="4782">DLQ 소비 전용 Processor(<code data-start="4748" data-end="4764">DlqReprocessor</code>)를 별도로 두어 재처리 가능</p></li></ul></li></ul><!--EndFragment-->
</body>
</html>

<html>
<body>
<!--StartFragment--><h2 data-start="1565" data-end="1590">2. LogProducer 개발 가이드</h2>
<h3 data-start="1592" data-end="1603">1. 목적</h3>
<p data-start="1604" data-end="1753"><code data-start="1604" data-end="1617">LogProducer</code>는 <strong data-start="1619" data-end="1676">Streaming Server 내부에서 파싱된 로그 데이터를 외부 메시지 브로커(Kafka 등)</strong> 로 전송하기 위한 표준 인터페이스입니다.<br data-start="1699" data-end="1702">
Agent, AI Server, 혹은 외부 통합 시스템으로 로그를 전송할 때 사용됩니다.</p>
<hr data-start="1755" data-end="1758">
<h3 data-start="1760" data-end="1775">2. 인터페이스 구조</h3>
<pre class="overflow-visible!" data-start="1776" data-end="1912"><div class="contain-inline-size rounded-2xl relative bg-token-sidebar-surface-primary"><div class="sticky top-9"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre! language-java"><span><span><span class="hljs-keyword">public</span></span><span> </span><span><span class="hljs-keyword">interface</span></span><span> </span><span><span class="hljs-title class_">LogProducer</span></span><span> {
  Mono&lt;Void&gt; </span><span><span class="hljs-title function_">sendLog</span></span><span><span class="hljs-params">(ParsedLogData logData, LogType logType, String agentId, String thNum)</span></span><span>;
}
</span></span></code></div></div></pre>
<h4 data-start="1914" data-end="1925">메서드 설명</h4>
<div class="_tableContainer_1rjym_1"><div tabindex="-1" class="group _tableWrapper_1rjym_13 flex w-fit flex-col-reverse">
메서드 | 반환 타입 | 설명
-- | -- | --
sendLog(ParsedLogData logData, LogType logType, String agentId, String thNum) | Mono<Void> | 로그 데이터를 비동기 방식으로 외부 브로커에 전송합니다. 실패 시 예외를 발생시켜 상위 레이어에서 복구할 수 있도록 합니다.

</div></div>
<hr data-start="3837" data-end="3840">
<h3 data-start="3842" data-end="3854">3. 구현 순서</h3>
<ol data-start="3855" data-end="4485">
<li data-start="3855" data-end="3963">
<p data-start="3858" data-end="3872"><strong data-start="3858" data-end="3872">DLQ 브로커 설정</strong></p>
<ul data-start="3876" data-end="3963">
<li data-start="3876" data-end="3918">
<p data-start="3878" data-end="3918">Kafka 사용 시 별도 DLQ 토픽(<code data-start="3899" data-end="3912">logmate-dlq</code>) 생성</p>
</li>
<li data-start="3922" data-end="3963">
<p data-start="3924" data-end="3963">메시지 포맷에 예외 요약 포함 (<code data-start="3942" data-end="3962">cause.getMessage()</code>)</p>
</li>
</ul>
</li>
<li data-start="3965" data-end="4389">
<p data-start="3968" data-end="3986"><strong data-start="3968" data-end="3986">DlqProducer 구현</strong></p>
<pre class="overflow-visible!" data-start="3990" data-end="4389"><div class="contain-inline-size rounded-2xl relative bg-token-sidebar-surface-primary"><div class="sticky top-9"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre! language-java"><span><span><span class="hljs-meta">@Component</span></span><span>
</span><span><span class="hljs-keyword">public</span></span><span> </span><span><span class="hljs-keyword">class</span></span><span> </span><span><span class="hljs-title class_">KafkaDlqProducer</span></span><span> </span><span><span class="hljs-keyword">implements</span></span><span> </span><span><span class="hljs-title class_">DlqProducer</span></span><span> {
    </span><span><span class="hljs-keyword">private</span></span><span> </span><span><span class="hljs-keyword">final</span></span><span> KafkaTemplate&lt;String, String&gt; kafkaTemplate;

    </span><span><span class="hljs-meta">@Override</span></span><span>
    </span><span><span class="hljs-keyword">public</span></span><span> </span><span><span class="hljs-keyword">void</span></span><span> </span><span><span class="hljs-title function_">send</span></span><span><span class="hljs-params">(String key, String message, Throwable cause)</span></span><span> {
        </span><span><span class="hljs-type">String</span></span><span> </span><span><span class="hljs-variable">payload</span></span><span> </span><span><span class="hljs-operator">=</span></span><span> </span><span><span class="hljs-string">"[DLQ] "</span></span><span> + message + </span><span><span class="hljs-string">" :: cause="</span></span><span> + cause.getMessage();
        kafkaTemplate.send(</span><span><span class="hljs-string">"logmate-dlq"</span></span><span>, key, payload);
    }
}
</span></span></code></div></div></pre>
</li>
<li data-start="4391" data-end="4485">
<p data-start="4394" data-end="4400"><strong data-start="4394" data-end="4400">통합</strong></p>
<ul data-start="4404" data-end="4485">
<li data-start="4404" data-end="4455">
<p data-start="4406" data-end="4455"><code data-start="4406" data-end="4419">LogConsumer</code> 또는 <code data-start="4423" data-end="4437">LogProcessor</code> 내부에서 에러 발생 시 호출</p>
</li>
<li data-start="4459" data-end="4485">
<p data-start="4461" data-end="4485">DLQ 전송 실패 자체도 별도 로깅 처리</p>
</li>
</ul>
</li>
</ol>
<hr data-start="4487" data-end="4490">
<h3 data-start="4492" data-end="4505">4. 패키지 위치</h3>
<p data-start="4506" data-end="4546"><code data-start="4506" data-end="4546">com.logmate.streaming.message.dlq.impl</code></p>
<hr data-start="4548" data-end="4551">
<h3 data-start="4553" data-end="4561">5. 팁</h3>
<ul data-start="4562" data-end="4782">
<li data-start="4562" data-end="4653">
<p data-start="4564" data-end="4583"><strong data-start="4564" data-end="4581">DLQ 메시지 포맷 통일</strong></p>
<ul data-start="4586" data-end="4653">
<li data-start="4586" data-end="4653">
<p data-start="4588" data-end="4653"><code data-start="4588" data-end="4599">timestamp</code>, <code data-start="4601" data-end="4616">originalTopic</code>, <code data-start="4618" data-end="4632">errorMessage</code>, <code data-start="4634" data-end="4646">stackTrace</code> 등 포함</p>
</li>
</ul>
</li>
<li data-start="4654" data-end="4707">
<p data-start="4656" data-end="4666"><strong data-start="4656" data-end="4664">모니터링</strong></p>
<ul data-start="4669" data-end="4707">
<li data-start="4669" data-end="4707">
<p data-start="4671" data-end="4707">DLQ 메시지 개수를 지표로 수집하여 장애 감지 트리거로 활용</p>
</li>
</ul>
</li>
<li data-start="4708" data-end="4782">
<p data-start="4710" data-end="4723"><strong data-start="4710" data-end="4721">운영 시나리오</strong></p>
<ul data-start="4726" data-end="4782">
<li data-start="4726" data-end="4782">
<p data-start="4728" data-end="4782">DLQ 소비 전용 Processor(<code data-start="4748" data-end="4764">DlqReprocessor</code>)를 별도로 두어 재처리 가능</p></li></ul></li></ul><!--EndFragment-->
</body>
</html>
<html>
<body>
<!--StartFragment--><h2 data-start="3342" data-end="3367">3. DlqProducer 개발 가이드</h2>
<h3 data-start="3369" data-end="3380">1. 목적</h3>
<p data-start="3381" data-end="3525"><code data-start="3381" data-end="3394">DlqProducer</code>는 <strong data-start="3396" data-end="3422">Dead Letter Queue(DLQ)</strong> 로 실패한 로그 메시지를 전송하여 유실을 방지하기 위한 인터페이스입니다.<br data-start="3463" data-end="3466">
주로 <code data-start="3469" data-end="3482">LogConsumer</code>나 <code data-start="3484" data-end="3497">LogPipeline</code>에서 파싱/처리 실패가 발생했을 때 호출됩니다.</p>
<hr data-start="3527" data-end="3530">
<h3 data-start="3532" data-end="3547">2. 인터페이스 구조</h3>
<pre class="overflow-visible!" data-start="3548" data-end="3650"><div class="contain-inline-size rounded-2xl relative bg-token-sidebar-surface-primary"><div class="sticky top-9"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre! language-java"><span><span><span class="hljs-keyword">public</span></span><span> </span><span><span class="hljs-keyword">interface</span></span><span> </span><span><span class="hljs-title class_">DlqProducer</span></span><span> {
  </span><span><span class="hljs-keyword">void</span></span><span> </span><span><span class="hljs-title function_">send</span></span><span><span class="hljs-params">(String key, String message, Throwable cause)</span></span><span>;
}
</span></span></code></div></div></pre>
<h4 data-start="3652" data-end="3663">메서드 설명</h4>
<div class="_tableContainer_1rjym_1"><div tabindex="-1" class="group _tableWrapper_1rjym_13 flex w-fit flex-col-reverse">
메서드 | 반환 타입 | 설명
-- | -- | --
send(String key, String message, Throwable cause) | void | 실패한 메시지와 예외 정보를 DLQ로 전송합니다. key는 원본 로그의 식별자 역할을 합니다.

</div></div>
<hr data-start="3837" data-end="3840">
<h3 data-start="3842" data-end="3854">3. 구현 순서</h3>
<ol data-start="3855" data-end="4485">
<li data-start="3855" data-end="3963">
<p data-start="3858" data-end="3872"><strong data-start="3858" data-end="3872">DLQ 브로커 설정</strong></p>
<ul data-start="3876" data-end="3963">
<li data-start="3876" data-end="3918">
<p data-start="3878" data-end="3918">Kafka 사용 시 별도 DLQ 토픽(<code data-start="3899" data-end="3912">logmate-dlq</code>) 생성</p>
</li>
<li data-start="3922" data-end="3963">
<p data-start="3924" data-end="3963">메시지 포맷에 예외 요약 포함 (<code data-start="3942" data-end="3962">cause.getMessage()</code>)</p>
</li>
</ul>
</li>
<li data-start="3965" data-end="4389">
<p data-start="3968" data-end="3986"><strong data-start="3968" data-end="3986">DlqProducer 구현</strong></p>
<pre class="overflow-visible!" data-start="3990" data-end="4389"><div class="contain-inline-size rounded-2xl relative bg-token-sidebar-surface-primary"><div class="sticky top-9"><div class="absolute end-0 bottom-0 flex h-9 items-center pe-2"><div class="bg-token-bg-elevated-secondary text-token-text-secondary flex items-center gap-4 rounded-sm px-2 font-sans text-xs"></div></div></div><div class="overflow-y-auto p-4" dir="ltr"><code class="whitespace-pre! language-java"><span><span><span class="hljs-meta">@Component</span></span><span>
</span><span><span class="hljs-keyword">public</span></span><span> </span><span><span class="hljs-keyword">class</span></span><span> </span><span><span class="hljs-title class_">KafkaDlqProducer</span></span><span> </span><span><span class="hljs-keyword">implements</span></span><span> </span><span><span class="hljs-title class_">DlqProducer</span></span><span> {
    </span><span><span class="hljs-keyword">private</span></span><span> </span><span><span class="hljs-keyword">final</span></span><span> KafkaTemplate&lt;String, String&gt; kafkaTemplate;

    </span><span><span class="hljs-meta">@Override</span></span><span>
    </span><span><span class="hljs-keyword">public</span></span><span> </span><span><span class="hljs-keyword">void</span></span><span> </span><span><span class="hljs-title function_">send</span></span><span><span class="hljs-params">(String key, String message, Throwable cause)</span></span><span> {
        </span><span><span class="hljs-type">String</span></span><span> </span><span><span class="hljs-variable">payload</span></span><span> </span><span><span class="hljs-operator">=</span></span><span> </span><span><span class="hljs-string">"[DLQ] "</span></span><span> + message + </span><span><span class="hljs-string">" :: cause="</span></span><span> + cause.getMessage();
        kafkaTemplate.send(</span><span><span class="hljs-string">"logmate-dlq"</span></span><span>, key, payload);
    }
}
</span></span></code></div></div></pre>
</li>
<li data-start="4391" data-end="4485">
<p data-start="4394" data-end="4400"><strong data-start="4394" data-end="4400">통합</strong></p>
<ul data-start="4404" data-end="4485">
<li data-start="4404" data-end="4455">
<p data-start="4406" data-end="4455"><code data-start="4406" data-end="4419">LogConsumer</code> 또는 <code data-start="4423" data-end="4437">LogProcessor</code> 내부에서 에러 발생 시 호출</p>
</li>
<li data-start="4459" data-end="4485">
<p data-start="4461" data-end="4485">DLQ 전송 실패 자체도 별도 로깅 처리</p>
</li>
</ul>
</li>
</ol>
<hr data-start="4487" data-end="4490">
<h3 data-start="4492" data-end="4505">4. 패키지 위치</h3>
<p data-start="4506" data-end="4546"><code data-start="4506" data-end="4546">com.logmate.streaming.message.dlq.impl</code></p>
<hr data-start="4548" data-end="4551">
<h3 data-start="4553" data-end="4561">5. 팁</h3>
<ul data-start="4562" data-end="4782">
<li data-start="4562" data-end="4653">
<p data-start="4564" data-end="4583"><strong data-start="4564" data-end="4581">DLQ 메시지 포맷 통일</strong></p>
<ul data-start="4586" data-end="4653">
<li data-start="4586" data-end="4653">
<p data-start="4588" data-end="4653"><code data-start="4588" data-end="4599">timestamp</code>, <code data-start="4601" data-end="4616">originalTopic</code>, <code data-start="4618" data-end="4632">errorMessage</code>, <code data-start="4634" data-end="4646">stackTrace</code> 등 포함</p>
</li>
</ul>
</li>
<li data-start="4654" data-end="4707">
<p data-start="4656" data-end="4666"><strong data-start="4656" data-end="4664">모니터링</strong></p>
<ul data-start="4669" data-end="4707">
<li data-start="4669" data-end="4707">
<p data-start="4671" data-end="4707">DLQ 메시지 개수를 지표로 수집하여 장애 감지 트리거로 활용</p>
</li>
</ul>
</li>
<li data-start="4708" data-end="4782">
<p data-start="4710" data-end="4723"><strong data-start="4710" data-end="4721">운영 시나리오</strong></p>
<ul data-start="4726" data-end="4782">
<li data-start="4726" data-end="4782">
<p data-start="4728" data-end="4782">DLQ 소비 전용 Processor(<code data-start="4748" data-end="4764">DlqReprocessor</code>)를 별도로 두어 재처리 가능</p></li></ul></li></ul><!--EndFragment-->
</body>
</html>