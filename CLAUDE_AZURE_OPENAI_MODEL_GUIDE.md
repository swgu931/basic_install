# Claude에서 다른 Azure OpenAI 모델 사용하기

> 이 문서는 **Claude Desktop/Claude.ai 자체에서 Azure OpenAI 모델을 직접 선택하는 방법**이 아니라, Claude 계열 클라이언트(특히 Claude Code)를 Azure OpenAI 엔드포인트에 연결하거나, Claude를 사용하는 애플리케이션에서 Azure OpenAI 모델을 교체하는 방법을 설명합니다.

## 먼저 알아둘 점

Claude.ai와 Claude Desktop은 기본적으로 Anthropic의 Claude 모델을 사용합니다. 따라서 Azure OpenAI의 GPT 모델을 Claude 앱의 모델 목록에서 바로 선택할 수는 없습니다.

Azure OpenAI 모델을 사용하려면 다음 중 하나가 필요합니다.

1. **OpenAI SDK 또는 Azure OpenAI SDK를 사용하는 애플리케이션에서 모델명을 변경**
2. **LiteLLM 같은 OpenAI 호환 프록시를 앞에 두고 Claude Code/클라이언트를 연결**
3. Azure OpenAI를 지원하는 별도 코딩 도구나 사내 게이트웨이를 사용

모델을 바꾸는 핵심은 일반적으로 다음 세 값입니다.

- Azure OpenAI 리소스의 **배포 이름(deployment name)**
- Azure OpenAI **API 버전(api-version)**
- Azure OpenAI **엔드포인트(endpoint)** 및 인증 정보

---

## 1. Azure OpenAI 배포 정보 확인

Azure Portal에서 다음 정보를 확인합니다.

| 항목 | 예시 |
|---|---|
| Endpoint | `https://my-resource.openai.azure.com/` |
| Deployment name | `gpt-4o-prod` |
| API version | `2024-10-21` |
| API key | Azure OpenAI 리소스의 키 |

중요: Azure OpenAI API 호출에서는 모델의 일반 이름(`gpt-4o`, `gpt-4.1` 등)보다 **Azure에서 만든 배포 이름**을 전달하는 경우가 많습니다. 예를 들어 모델이 GPT-4o이고 배포 이름이 `gpt-4o-prod`라면 `model` 값에는 `gpt-4o-prod`를 사용합니다.

---

## 2. 직접 사용하는 애플리케이션의 모델 변경

### Python 예시

```bash
pip install openai
```

```python
import os
from openai import AzureOpenAI

client = AzureOpenAI(
    api_key=os.environ["AZURE_OPENAI_API_KEY"],
    api_version=os.environ.get("AZURE_OPENAI_API_VERSION", "2024-10-21"),
    azure_endpoint=os.environ["AZURE_OPENAI_ENDPOINT"],
)

response = client.chat.completions.create(
    model=os.environ["AZURE_OPENAI_DEPLOYMENT"],
    messages=[
        {"role": "user", "content": "안녕하세요."}
    ],
)

print(response.choices[0].message.content)
```

환경 변수 설정 예시:

```bash
export AZURE_OPENAI_API_KEY="<your-api-key>"
export AZURE_OPENAI_ENDPOINT="https://<resource-name>.openai.azure.com/"
export AZURE_OPENAI_API_VERSION="2024-10-21"
export AZURE_OPENAI_DEPLOYMENT="<deployment-name>"
```

Windows PowerShell:

```powershell
$env:AZURE_OPENAI_API_KEY = "<your-api-key>"
$env:AZURE_OPENAI_ENDPOINT = "https://<resource-name>.openai.azure.com/"
$env:AZURE_OPENAI_API_VERSION = "2024-10-21"
$env:AZURE_OPENAI_DEPLOYMENT = "<deployment-name>"
```

### JavaScript/TypeScript 예시

```bash
npm install openai
```

```javascript
import "dotenv/config";
import { AzureOpenAI } from "openai";

const client = new AzureOpenAI({
  apiKey: process.env.AZURE_OPENAI_API_KEY,
  endpoint: process.env.AZURE_OPENAI_ENDPOINT,
  apiVersion: process.env.AZURE_OPENAI_API_VERSION || "2024-10-21",
  deployment: process.env.AZURE_OPENAI_DEPLOYMENT,
});

const response = await client.chat.completions.create({
  model: process.env.AZURE_OPENAI_DEPLOYMENT,
  messages: [{ role: "user", content: "안녕하세요." }],
});

console.log(response.choices[0].message.content);
```

---

## 3. Claude Code에서 Azure OpenAI를 사용하려는 경우

Claude Code는 기본적으로 Anthropic API를 사용하며, Azure OpenAI를 공식 API 공급자로 직접 선택하는 설정은 제공되지 않을 수 있습니다. 이 경우 **OpenAI 호환 프록시**를 사용해야 합니다.

가장 일반적인 구조는 다음과 같습니다.

```text
Claude Code 또는 클라이언트
        ↓ OpenAI 호환 API
LiteLLM Proxy
        ↓ Azure OpenAI API
Azure OpenAI 배포 모델
```

단, Claude Code의 현재 버전이 OpenAI 호환 엔드포인트와 사용자 지정 모델 공급자를 지원하는지 먼저 확인해야 합니다. 지원하지 않는 경우에는 Claude Code에 억지로 환경 변수만 설정하는 방식으로 연결되지 않습니다.

### LiteLLM 설치

```bash
pip install 'litellm[proxy]'
```

### `config.yaml` 작성

```yaml
model_list:
  - model_name: azure-gpt-4o
    litellm_params:
      model: azure/<AZURE_DEPLOYMENT_NAME>
      api_base: https://<RESOURCE_NAME>.openai.azure.com/
      api_version: 2024-10-21
      api_key: os.environ/AZURE_OPENAI_API_KEY

  - model_name: azure-gpt-4.1
    litellm_params:
      model: azure/<ANOTHER_DEPLOYMENT_NAME>
      api_base: https://<RESOURCE_NAME>.openai.azure.com/
      api_version: 2024-10-21
      api_key: os.environ/AZURE_OPENAI_API_KEY
```

실행:

```bash
export AZURE_OPENAI_API_KEY="<your-api-key>"
litellm --config config.yaml --port 4000
```

프록시가 정상 실행되면 다음과 같이 요청할 수 있습니다.

```bash
curl http://localhost:4000/v1/chat/completions \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer anything" \
  -d '{
    "model": "azure-gpt-4o",
    "messages": [
      {"role": "user", "content": "안녕하세요."}
    ]
  }'
```

이 방식에서 `azure-gpt-4o`를 `azure-gpt-4.1`로 바꾸면 다른 Azure OpenAI 배포로 요청을 보낼 수 있습니다.

> 보안 권장사항: 실제 운영 환경에서는 `config.yaml`에 API 키를 직접 입력하지 말고 환경 변수, Azure Key Vault 또는 관리형 ID를 사용하세요.

---

## 4. 모델을 바꾸는 방법

### 환경 변수 방식

```bash
export AZURE_OPENAI_DEPLOYMENT="gpt-4.1-prod"
```

애플리케이션이 이 환경 변수를 `model` 또는 `deployment` 값으로 사용한다면 재시작 후 새 배포 모델이 사용됩니다.

### LiteLLM 모델 별칭 방식

`config.yaml`에 배포별 별칭을 추가합니다.

```yaml
model_list:
  - model_name: fast
    litellm_params:
      model: azure/gpt-4o-prod
      api_base: https://<RESOURCE_NAME>.openai.azure.com/
      api_version: 2024-10-21
      api_key: os.environ/AZURE_OPENAI_API_KEY

  - model_name: reasoning
    litellm_params:
      model: azure/o4-mini-prod
      api_base: https://<RESOURCE_NAME>.openai.azure.com/
      api_version: 2024-10-21
      api_key: os.environ/AZURE_OPENAI_API_KEY
```

이후 요청의 `model`만 변경합니다.

```json
{
  "model": "reasoning",
  "messages": [
    {"role": "user", "content": "문제를 분석해 주세요."}
  ]
}
```

---

## 5. 인증 방식

### API 키 방식

가장 간단한 방식입니다.

```bash
export AZURE_OPENAI_API_KEY="<key>"
```

키를 소스 코드, Git 저장소, 셸 기록, 로그에 남기지 않도록 주의합니다.

### Microsoft Entra ID 방식

운영 환경에서는 API 키보다 Microsoft Entra ID 인증과 관리형 ID를 권장합니다. SDK에서 토큰 자격 증명을 사용하도록 구성하고, 해당 사용자 또는 애플리케이션에 Azure OpenAI 사용 권한을 부여해야 합니다.

구체적인 권한과 인증 코드는 사용하는 SDK 버전 및 배포 모델에 따라 달라질 수 있으므로 Microsoft 공식 문서의 현재 Azure OpenAI 인증 예제를 기준으로 구성하세요.

---

## 6. 문제 해결 체크리스트

### `404 DeploymentNotFound`

- `model`에 모델 제품명 대신 **배포 이름**을 넣었는지 확인합니다.
- Azure Portal의 배포 이름과 철자, 대소문자가 일치하는지 확인합니다.
- 올바른 Azure OpenAI 리소스의 endpoint를 사용했는지 확인합니다.

### `401` 또는 `403`

- API 키가 올바른지 확인합니다.
- 키가 다른 Azure 리소스의 키가 아닌지 확인합니다.
- Entra ID를 사용하는 경우 필요한 RBAC 권한이 있는지 확인합니다.
- 네트워크 제한, Private Endpoint, 방화벽 설정을 확인합니다.

### `400 Bad Request`

- 모델이 사용하는 API 형식이 `chat.completions`인지 `responses`인지 확인합니다.
- 해당 모델과 API 버전의 조합이 지원되는지 확인합니다.
- 메시지 형식, 지원되지 않는 파라미터(`temperature`, `response_format` 등)를 확인합니다.

### Claude Code에서 동작하지 않음

- Claude Code가 현재 사용자 지정 OpenAI 호환 endpoint를 지원하는지 확인합니다.
- 단순히 `OPENAI_API_KEY`만 설정하는 것으로 Anthropic 전용 클라이언트가 Azure OpenAI로 바뀌는 것은 아닙니다.
- LiteLLM 같은 프록시가 실제로 실행 중인지 확인합니다.
- 먼저 `curl` 또는 작은 Python 프로그램으로 프록시와 Azure OpenAI 연결을 각각 테스트합니다.

---

## 7. 권장 운영 구성

- 개발/테스트/운영용 Azure OpenAI 배포 이름을 분리합니다.
- 모델 교체는 소스 코드 수정 대신 환경 변수나 설정 파일로 관리합니다.
- API 키는 `.env`에 두더라도 Git에 커밋하지 않습니다.
- 사용량, 지연 시간, 오류율, 토큰 비용을 기록합니다.
- 모델마다 컨텍스트 길이, 도구 호출, 이미지 입력, 구조화 출력 지원 여부가 다를 수 있으므로 교체 후 회귀 테스트를 실행합니다.
- Azure OpenAI의 지역별 모델 가용성과 quota를 확인합니다.

## 요약

- Claude.ai/Claude Desktop에서 Azure OpenAI 모델을 바로 선택할 수 있는 것은 아닙니다.
- 애플리케이션에서는 `model` 또는 `deployment` 값을 Azure 배포 이름으로 변경합니다.
- Claude Code에 연결하려면 OpenAI 호환 프록시가 필요할 수 있습니다.
- 가장 중요한 설정은 `endpoint`, `api-version`, `API key`, `deployment name`입니다.
- Claude Code의 정확한 연결 방법은 사용 중인 Claude 제품과 버전에 따라 달라지므로, 적용 전에 해당 버전의 사용자 지정 provider 지원 여부를 확인해야 합니다.
