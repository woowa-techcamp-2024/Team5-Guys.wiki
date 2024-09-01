> [!NOTE]
> Sentry를 참고하여 'Logbat' Logback Appender를 커스텀하여 만들어봤습니다.

## 왜 SentryAppender에서는 UnsynchronizedAppenderBase를 사용했을까?

### AppenderBase

- 기본적인 AppenderBase
- doAppend메서드에 `synchronized` 블록으로 동기화됨 → 동기화 범위가 상대적으로 큼

### UnsynchronizedAppenderBase

- 동기화되지 않은 AppenderBase
    - 따라서 여러 메서드가 동시에 doAppend메서드를 구현할 수 있음
    - 커스텀한 동기화 조절이 가능함 → 동기화된 BlockingQueue를 사용한다면 UnsyncrhonizedAppenderBase를 상속해서 구현하면 됨

## 백엔드로 API를 보내줄 HttpClient는 뭘 쓰면 좋을까?

- 라이브러리로 배포할 계획인 점으로, 개발하려는 Java SDK에는 최대한 의존성을 포함하지 않고자 했습니다. 
따라서 외부 Client를 이용하지 않고, Java 내장의 HttpClient를 이용했습니다.

## 설정 파일을 읽는 방법

### 외부 라이브러리를 배제해야할까? 포함해야할까?

Java 내부에 Properteis는 읽을 수 있는 클래스가 있지만, yaml을 읽을 수 있는 유틸리티가 존재하지 않았습니다.

따라서 처음에는 가장 가볍게 jar를 구성하고자, yaml은 간단하게 필요한 부분만 직접 파싱하고자 했습니다.
### Load YAML

```java
    private static boolean loadYaml(Map<String, String> config, String filename) {
        try (InputStream is = LogbatConfigLoader.class.getClassLoader()
            .getResourceAsStream(filename);
            BufferedReader reader = new BufferedReader(new InputStreamReader(is))) {

            String line;
            boolean inLogbatSection = false;
            int logbatIndentation = -1;

            while ((line = reader.readLine()) != null) {
                line = line.replaceAll("\\s+$", "");

                if (line.isEmpty() || line.startsWith("#")) {
                    continue;
                }

                if (line.startsWith("logbat:")) {
                    inLogbatSection = true;
                    logbatIndentation = line.indexOf("logbat:");
                    continue;
                }

                if (inLogbatSection) {
                    int currentIndentation = line.indexOf(line.trim());

                    if (currentIndentation <= logbatIndentation) {
                        break;
                    }

                    String[] parts = line.trim().split(":\\s*", 2);
                    if (parts.length == 2) {
                        String key = parts[0].trim();
                        String value = parts[1].trim();

                        if (value.startsWith("\"") && value.endsWith("\"")) {
                            value = value.substring(1, value.length() - 1);
                        }
                        config.put("logbat." + key, value);
                    }
                }
            }

            if (!config.isEmpty()) {
                System.out.println("Loaded YAML config: " + config);
            }
            return !config.isEmpty();
        } catch (Exception e) {
            System.err.println("Could not load " + filename + ": " + e.getMessage());
            return false;
        }
    }
```
### Load Properties
```java
    private static boolean loadProperties(Map<String, String> config, String filename) {
        try (InputStream is = LogbatConfigLoader.class.getClassLoader()
            .getResourceAsStream(filename)) {
            if (is == null) {
                System.err.println("Resource not found: " + filename);
                return false;
            }

            Properties props = new Properties();
            props.load(is);

            for (String key : props.stringPropertyNames()) {
                if (key.startsWith("logbat.")) {
                    config.put(key, props.getProperty(key));
                }
            }
            return !config.isEmpty();
        } catch (IOException e) {
            System.err.println("Could not load " + filename + ": " + e.getMessage());
            return false;
        }
    }
}
```

### 하지만,,
직접 yaml을 파싱하다보니, 다양한 Client의 yml을 모두 커버하지 못하는 문제가 발생했고, 
yaml을 파싱하는 로직에 대해서는 라이브러리 'SnakeYaml'을 도입하여 파싱했습니다.


```java
    /**
    * Loads the configuration from a YAML file.
    */
    @Override
    void load() {
        try (InputStream inputStream = LogBatConfigLoader.class.getClassLoader()
            .getResourceAsStream(filename)) {
            if (inputStream == null) {
                return;
            }
            Yaml yaml = new Yaml();
            Map<String, Object> map = yaml.load(inputStream);
            if (map != null && map.containsKey("logbat")) {
                Object logBatConfig = map.get("logbat");
                if (logBatConfig instanceof Map<?, ?>) {
                    Map<String, String> logBatConfigMap = (Map<String, String>) logBatConfig;
                    CONFIG_MAP.putAll(logBatConfigMap);
                }
            }
        } catch (IOException e) {
            System.err.println("Could not load " + filename + ": " + e.getMessage());
        }
    }
```

## 발생하는 로그를 Buffering하기




## ScheduledExecutorService를 이용하여 주기적으로 전송하기




## Graceful Shutdown 시 버퍼에 남은 로그를 전송하기



## How To Use?



## 관련 PR 링크

- [Feat/#75 Logbat Java SDK 프로젝트 세팅 및 테스트](https://github.com/woowa-techcamp-2024/Team5-Guys/pull/78)
- [Feat/#99 Logbat Java SDK 최소 기능 구현](https://github.com/woowa-techcamp-2024/Team5-Guys/pull/104)