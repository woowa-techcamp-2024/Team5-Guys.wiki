### Sentry를 참고하여 'Logbat' Logback Appender를 커스텀하여 만들어봤습니다.

## 1. 왜 SentryAppender에서는 UnsynchronizedAppenderBase를 사용했을까?

### AppenderBase

- 기본적인 AppenderBase
- doAppend메서드에 syncrhonized 블록으로 동기화처리가 돼있음
    - 따라서 동기화 범위가 상대적으로 큼

### UnsynchronizedAppenderBase

- 동기화되지 않은 AppenderBase
    - 따라서 여러 메서드가 동시에 doAppend메서드를 구현할 수 있음
    - 커스텀한 동기화 조절이 가능함 → 동기화된 BlockingQueue를 사용한다면 UnsyncrhonizedAppenderBase를 상속해서 구현하면 됨

---

## 2. 백엔드로 API를 보내줄 HttpClient는 뭘 쓰면 좋을까?

- 라이브러리로 배포할 계획인 점으로, 개발하려는 Java SDK에는 최대한 의존성을 포함하지 않고자 했습니다. 
따라서 외부 Client를 이용하지 않고, Java 내장의 HttpClient를 이용했습니다.

---
## 3. 설정 파일을 읽는 방법

### 외부 라이브러리를 배제해야할까? 포함해야할까?

처음에는 가장 가볍게 jar를 구성하고자, 간단하게 필요한 부분만 직접 파싱하고자 했습니다.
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


