### **Gemini CLI + Vertex AI 配置**

**目标**：在一台干净的 Linux (Ubuntu/Debian) 系统上，完整地安装并配置 `gemini-cli`，使其能稳定地使用 Google Cloud Vertex AI 作为后端。

#### **第一步：前提条件与安装**

1.  **准备 Google Cloud 项目**：

      * 您需要一个已创建的 Google Cloud 项目。
      * 该项目必须关联到一个**有效的结算账号 (Billing Account)**。

2.  **安装 Google Cloud CLI (`gcloud`)**：

      * `gcloud` 是所有操作的核心工具。如果尚未安装，请执行以下命令：
        ```bash
        # 1. 安装必要的依赖包
        sudo apt-get install apt-transport-https ca-certificates gnupg curl

        # 2. 导入 Google Cloud 公钥
        curl https://packages.cloud.google.com/apt/doc/apt-key.gpg | sudo gpg --dearmor -o /usr/share/keyrings/cloud.google.gpg

        # 3. 添加 gcloud CLI 的软件包源
        echo "deb [signed-by=/usr/share/keyrings/cloud.google.gpg] https://packages.cloud.google.com/apt cloud-sdk main" | sudo tee -a /etc/apt/sources.list.d/google-cloud-sdk.list

        # 4. 更新软件包列表并安装
        sudo apt-get update && sudo apt-get install google-cloud-cli
        ```

#### **第二步：云端 API 配置**

1.  **启用 Vertex AI API**：
      * 访问 [Google Cloud API 库](https://console.cloud.google.com/apis/library)，搜索 `Vertex AI API`，并确保它处于“已启用”状态。

#### **第三步：本地身份验证 (为 `gemini-cli` 等程序创建凭证)**

这个部分的目的是创建 `gemini-cli` 需要的 `application_default_credentials.json` 文件。

1.  **执行应用默认凭证登录**：

      * 运行标准登录命令，它会尝试打开浏览器：
        ```bash
        gcloud auth application-default login
        ```

2.  **（故障排查）使用 `--no-launch-browser` 模式**：

      * 如果上一步因为代理、网络或未知原因，在浏览器授权成功后本地依然失败（表现为 `gcloud info` 中 `Account: [None]`），请使用此手动模式：
        ```bash
        gcloud auth application-default login --no-launch-browser
        ```
      * **流程**：手动复制终端里给出的URL到浏览器 -\> 登录授权 -\> 复制浏览器页面上的授权码 -\> 粘贴回终端并按回车。

3.  **设置配额项目**：

      * 在成功登录后，`gcloud` 会提示一个关于“Quota Project”的警告。运行以下命令解决它，并将项目ID直接写入凭证文件（请替换 `PROJECT_ID`）：
        ```bash
        gcloud auth application-default set-quota-project PROJECT_ID
        ```

#### **第四步：gcloud 工具自身配置（可选但强烈推荐）**

这个部分是为了让您自己在使用 `gcloud` 命令时体验更好，并确保本地上下文一致。

1.  **登录 `gcloud` 工具本身**：
    ```bash
    gcloud auth login
    ```
2.  **为 `gcloud` 设置默认项目**：
    ```bash
    gcloud config set project PROJECT_ID
    ```
      * **说明**：完成这一步，就实现了您所说的“**确保外部引用（ADC凭证里的配额项目）和本地gcloud上下文（`gcloud`自己的默认项目）一致**”，是规范的做法。

#### **第五步：本地环境变量配置**

这是为 `gemini-cli` 提供运行所需的最终上下文。

1.  **编辑 `.bashrc` 文件** (`nano ~/.bashrc`)，在文件末尾添加以下三行（请替换 `PROJECT_ID`）：
    ```bash
    # Gemini CLI - Vertex AI Configuration
    export GOOGLE_GENAI_USE_VERTEXAI=true
    export GOOGLE_CLOUD_PROJECT="PROJECT_ID"
    export GOOGLE_CLOUD_LOCATION="us-central1"
    ```

#### **第六步：运行与验证**

1.  **启动新终端**：关闭所有终端，然后打开一个全新的终端。
2.  **运行 Gemini CLI**：
    ```bash
    gemini
    ```
    程序应该能顺利启动并正常工作。
