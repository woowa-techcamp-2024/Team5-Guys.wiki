# LogBat JavaScript SDK 구현 과정

LogBat JavaScript SDK는 웹 애플리케이션에서 로그를 효율적으로 수집하고 중앙 서버로 전송하는 기능을 제공합니다. 이 SDK의 주요 구현 단계와 특징을 살펴보겠습니다.

## 1. 클래스 구조 설정

```tsx
class LogBat {
    private static appKey: string = '';
    private static apiEndpoint: string = '<https://api.logbat.info/logs>';
    private static originalConsole: { ... };
    private static isInitialized: boolean = false;
    private static logQueue: Array<{level: string, data: string, timestamp: string}> = [];
    private static batchInterval: number = 1000; // 1 second
    private static batchTimeoutId: number | null = null;
    private static maxQueueSize: number = 100 * 1024; // 100 KB
    private static currentQueueSize: number = 0;

    // ... 메서드들
}

```

- 정적 클래스로 구현하여 싱글톤 패턴을 적용했습니다.
- 주요 설정값과 상태를 private 정적 필드로 관리합니다.

## 2. 초기화 메서드 구현

```tsx
public static init(config: { appKey: string }): void {
    if (this.isInitialized) {
        console.warn('LogBat SDK is already initialized. Ignoring repeated initialization.');
        return;
    }

    this.appKey = config.appKey;
    this.overrideConsoleMethods();
    this.isInitialized = true;
    this.scheduleBatch();
}

```

- 사용자가 제공한 appKey로 SDK를 초기화합니다.
- 중복 초기화를 방지하기 위한 검사를 수행합니다.
- 콘솔 메서드를 오버라이드하고 배치 처리를 스케줄링합니다.

## 3. 콘솔 메서드 오버라이딩

```tsx
private static originalConsole: {
    trace: typeof console.trace
    debug: typeof console.debug
    info: typeof console.info
    log: typeof console.log
    warn: typeof console.warn
    error: typeof console.error
};

private static overrideConsoleMethods(): void {
    this.originalConsole = {
        trace: console.trace,
        debug: console.debug,
        info: console.info,
        log: console.log,
        warn: console.warn,
        error: console.error
    };

    console.trace = (...args: any[]): void => { this.trace(...args); };
    console.debug = (...args: any[]): void => { this.debug(...args); };
    console.info = (...args: any[]): void => { this.info(...args); };
    console.log = (...args: any[]): void => { this.log(...args); };
    console.warn = (...args: any[]): void => { this.warn(...args); };
    console.error = (...args: any[]): void => { this.error(...args); };
}

public static trace(...args: any[]): void {
    this.originalConsole.trace(...args);
    this.queueLog('trace', args);
}

// 다른 메서드들 (debug, info, log, warn, error)도 유사한 방식으로 구현

```

- JavaScript의 동적 특성을 활용하여 기존 `console` 메서드들을 `originalConsole` 객체에 저장한 후 재정의합니다.
- 각 오버라이드된 메서드는 먼저 `originalConsole`의 해당 메서드를 호출하여 기존 콘솔 기능을 그대로 유지합니다.
- 그 후에 로그를 큐에 추가하는 `queueLog` 메서드를 호출하여 로그 수집 기능을 수행합니다.

### originalConsole 활용의 이점

1. **기존 기능 보존**: 개발자들은 여전히 익숙한 방식으로 `console.log()`, `console.error()` 등을 사용할 수 있습니다. 이 메서드들은 여전히 브라우저 콘솔에 출력됩니다.
2. **투명한 통합**: LogBat SDK를 적용해도 애플리케이션의 기존 로깅 동작이 변경되지 않습니다. 이는 기존 프로젝트에 쉽게 통합할 수 있음을 의미합니다.
3. **디버깅 용이성**: 개발 과정에서 브라우저 콘솔을 통한 디버깅이 여전히 가능합니다. LogBat으로의 로그 전송과 별개로 콘솔 출력이 유지됩니다.
4. **유연성**: 필요에 따라 특정 로그를 콘솔에만 출력하거나 LogBat으로만 전송하는 등의 세밀한 제어가 가능합니다.
5. **하위 호환성**: 기존의 console 메서드를 사용하는 서드파티 라이브러리나 레거시 코드와의 호환성이 유지됩니다.

이러한 방식으로 구현함으로써, LogBat SDK는 기존 로깅 시스템을 방해하지 않으면서도 추가적인 로그 수집 및 중앙화 기능을 제공합니다. 이는 개발자 경험을 해치지 않으면서 강력한 로깅 기능을 추가할 수 있게 해주는 우아한 해결책입니다.

## 4. 로그 큐잉 및 배치 처리

```tsx
private static queueLog(level: string, args: any[]): void {
    const logData = {
        level: level,
        data: args.map(arg =>
            typeof arg === 'object' ? JSON.stringify(arg) : String(arg)
        ).join(' '),
        timestamp: new Date().toISOString()
    };

    const logSize = JSON.stringify(logData).length;
    this.logQueue.push(logData);
    this.currentQueueSize += logSize;
    if (this.currentQueueSize > this.maxQueueSize) {
        this.sendBatch();
    }
    else {
        this.scheduleBatch();
    }
}

```

- 로그를 즉시 전송하지 않고 큐에 추가합니다.
- 큐 크기가 임계값(100KB)을 초과하면 즉시 전송을 시작합니다.
- 그렇지 않으면 배치 전송을 스케줄링합니다.

## 5. 비동기 배치 전송

```tsx
private static async sendBatch(): Promise<void> {
    if (this.logQueue.length === 0) return;

    const batchToSend = [...this.logQueue];
    this.logQueue = [];
    this.currentQueueSize = 0;

    try {
        const response = await fetch(this.apiEndpoint, {
            method: 'POST',
            headers: {
                'Content-Type': 'application/json',
                'App-Key': this.appKey
            },
            body: JSON.stringify(batchToSend),
        });
        if (!response.ok) {
            throw new Error(`HTTP error! status: ${response.status}`);
        }
    } catch (err) {
        this.originalConsole.error('Failed to send log batch:', err);
    }
}

```

- 누적된 로그를 비동기적으로 서버에 전송합니다.
- `fetch` API를 사용하여 HTTP 요청을 보냅니다.
- 전송 실패 시 원래의 콘솔에 오류를 기록합니다.

## 6. 글로벌 객체에 노출

```tsx
if (typeof window !== 'undefined') {
    (window as any).LogBat = LogBat;
}

export default LogBat;

```

- 브라우저 환경에서 `window` 객체에 `LogBat`을 추가하여 전역 접근을 가능하게 합니다.
- 모듈 시스템을 통한 임포트도 지원합니다.

이러한 구현을 통해 LogBat JavaScript SDK는 효율적이고 사용하기 쉬운 로깅 솔루션을 제공합니다. JavaScript의 동적 특성을 활용하여 기존 콘솔 기능을 확장하면서도, 비동기 처리와 배치 전송을 통해 성능 영향을 최소화했습니다.

---

### 관련 PR

- https://github.com/woowa-techcamp-2024/Team5-Guys/pull/35

- https://github.com/woowa-techcamp-2024/Team5-Guys/pull/105