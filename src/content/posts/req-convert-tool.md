---
title: Curl to Python 请求转换器工具
published: 2026-01-12
description: "将 Chrome 开发者工具中复制的 curl 命令快速转换为 Python requests 代码。"
---

这个工具可以将 Chrome 开发者工具中复制的 curl 命令快速转换为 Python 常量，方便使用 requests 库发送相同的请求。

## 使用方法

1. 在 Chrome 开发者工具的 Network 标签中，右键点击请求 → Copy → Copy as cURL
2. 将复制的 curl 命令粘贴到下方文本框中
3. 点击 `转换为 Python` 按钮
4. 复制生成的 Python 代码并使用

## 转换工具

<div id="curl-converter">
  <div style="margin-bottom: 1rem;">
    <label for="curl-input" style="display: block; margin-bottom: 0.5rem; font-weight: bold;">粘贴 curl 命令:</label>
    <textarea id="curl-input" rows="10" style="width: 100%; font-family: var(--ec-codeFontFml); padding: 0.5rem; color: var(--tw-prose-body); background: #0a1016; border: 1px solid var(--line-color); border-radius: 0.375rem;" placeholder="粘贴 curl 命令到这里..."></textarea>
  </div>
  
  <div style="margin-bottom: 1rem;">
    <button id="convert-btn" style="padding: 0.5rem 1rem; background-color: var(--primary); color: white; border: none; border-radius: 0.375rem; cursor: pointer; transition: background-color 0.2s;">转换为 Python</button>
    <button id="clear-btn" style="padding: 0.5rem 1rem; background-color: var(--btn-regular-bg-hover); color: var(--btn-content); border: none; border-radius: 0.375rem; cursor: pointer; margin-left: 0.5rem; transition: background-color 0.2s;">清除</button>
  </div>
  
  <div style="margin-bottom: 1rem;">
    <label for="python-output" style="display: block; margin-bottom: 0.5rem; font-weight: bold;">生成的 Python 代码:</label>
    <textarea id="python-output" rows="15" style="width: 100%; font-family: var(--ec-codeFontFml); padding: 0.5rem; color: var(--tw-prose-body); background: #0a1016; border: 1px solid var(--line-color); border-radius: 0.375rem;" readonly></textarea>
  </div>
  
  <div style="margin-bottom: 1rem;">
    <button id="copy-btn" style="padding: 0.5rem 1rem; background-color: var(--btn-regular-bg); color: var(--btn-content); border: none; border-radius: 0.375rem; cursor: pointer; transition: background-color 0.2s;">复制代码</button>
    <span id="copy-status" style="margin-left: 0.5rem;"></span>
  </div>
</div>

<script>
// 立即执行，支持 SPA 导航
(function () {
  // 解析 curl 命令的函数 - 使用类 shell 的标记化
  function parseCurl(curlCommand) {
    const result = { url: "", cookies: {}, headers: {}, data: "" };

    // 合并反斜杠换行符（支持 Windows 和 Unix 换行符）
    let command = curlCommand.replace(/\\\s*\r?\n\s*/g, " ").trim();
    
    // 标记化：解析类 shell 的命令行参数
    const tokens = [];
    let currentToken = "";
    let inSingleQuote = false;
    let inDoubleQuote = false;
    let escapeNext = false;
    
    for (let i = 0; i < command.length; i++) {
      const char = command[i];
      
      // 处理转义状态
      if (escapeNext) {
        currentToken += char;
        escapeNext = false;
        continue;
      }
      
      // 在单引号内，反斜杠没有特殊含义（除了无法转义单引号本身）
      if (char === "\\" && !inSingleQuote) {
        escapeNext = true;
        currentToken += char;
        continue;
      }
      
      // 处理单引号
      if (char === "'") {
        if (!inDoubleQuote) {
          // 不在双引号内：单引号切换状态
          inSingleQuote = !inSingleQuote;
        }
        // 无论是否在双引号内，单引号字符都添加到标记中
        currentToken += char;
        continue;
      }
      
      // 处理双引号
      if (char === '"') {
        if (!inSingleQuote) {
          // 不在单引号内：双引号切换状态
          inDoubleQuote = !inDoubleQuote;
        }
        // 无论是否在单引号内，双引号字符都添加到标记中
        currentToken += char;
        continue;
      }
      
      // 处理空格（分隔标记）
      if (char === " " && !inSingleQuote && !inDoubleQuote) {
        if (currentToken.trim()) {
          tokens.push(currentToken.trim());
          currentToken = "";
        }
        continue;
      }
      
      // 其他字符：直接添加到当前标记
      currentToken += char;
    }
    
    // 添加最后一个标记
    if (currentToken.trim()) {
      tokens.push(currentToken.trim());
    }
    
    // 预处理：分割等号形式的参数（如 --data-raw='value'）
    const processedTokens = [];
    for (const token of tokens) {
      // 如果标记包含等号且不在引号内，分割它
      // 简单检查：如果以 - 开头且包含等号，分割为选项和值
      if (token.startsWith("-") && token.includes("=")) {
        const eqIndex = token.indexOf("=");
        const optionPart = token.substring(0, eqIndex);
        const valuePart = token.substring(eqIndex + 1);
        
        // 如果选项部分包含空格，需要进一步处理（但这种情况很少见）
        processedTokens.push(optionPart);
        processedTokens.push(valuePart);
      } else {
        processedTokens.push(token);
      }
    }
    
    // 第二步：合并等号作为独立标记的情况（如 --data-raw = 'value'）
    const finalTokens = [];
    for (let i = 0; i < processedTokens.length; i++) {
      const token = processedTokens[i];
      
      // 如果当前标记以 - 开头，下一个标记是等号，再下一个标记是值
      if (token.startsWith("-") && 
          i + 2 < processedTokens.length && 
          processedTokens[i + 1] === "=") {
        // 选项、等号、值的形式：合并为选项和值
        finalTokens.push(token);
        finalTokens.push(processedTokens[i + 2]);
        i += 2; // 跳过等号和值标记
      } else if (token.startsWith("-") && 
                 i + 1 < processedTokens.length && 
                 processedTokens[i + 1] === "=") {
        // 选项和等号，但没有值（异常情况）
        finalTokens.push(token);
        finalTokens.push(processedTokens[i + 1]);
        i += 1; // 跳过等号
      } else {
        finalTokens.push(token);
      }
    }
    
    // 处理标记
    for (let i = 0; i < finalTokens.length; i++) {
      const token = finalTokens[i];
      
      // 跳过 curl 命令本身
      if (token === "curl") {
        continue;
      }
      
      // 处理 URL (curl 后的第一个非选项参数)
      if (!result.url && !token.startsWith("-")) {
        // 移除引号
        result.url = token.replace(/^['"]|['"]$/g, "");
        continue;
      }
      
      // 处理选项
      if (token.startsWith("-")) {
        let option = token;
        let value = null;
        
        // 检查是否有等号形式，如 --data-raw='data'
        // 注意：等号形式的参数已经在预处理阶段被分割，所以这里不应该再找到等号
        // 但如果还有等号，仍然处理它（作为后备）
        const eqIndex = token.indexOf("=");
        if (eqIndex !== -1) {
          option = token.substring(0, eqIndex);
          value = token.substring(eqIndex + 1);
        } else {
          // 下一个标记是值
          if (i + 1 < finalTokens.length) {
            value = finalTokens[i + 1];
            i++; // 跳过值标记
          }
        }
        
        if (!value) continue;
        
        // 根据选项类型处理
        switch (option) {
          case "-H":
          case "--header":
            const headerStr = value.replace(/^['"]|['"]$/g, "");
            const separatorIndex = headerStr.indexOf(":");
            if (separatorIndex !== -1) {
              const name = headerStr.substring(0, separatorIndex).trim();
              const headerValue = headerStr.substring(separatorIndex + 1).trim();
              result.headers[name] = headerValue;
            }
            break;
            
          case "-b":
          case "--cookie":
            const cookieStr = value.replace(/^['"]|['"]$/g, "");
            const cookies = cookieStr.split(";").map(c => c.trim()).filter(c => c);
            cookies.forEach(cookie => {
              const [name, ...valueParts] = cookie.split("=");
              if (name && valueParts.length > 0) {
                result.cookies[name.trim()] = valueParts.join("=").trim();
              }
            });
            break;
            
          case "--data-raw":
          case "--data":
          case "-d":
            result.data = value.replace(/^['"]|['"]$/g, "");
            break;
            
          // 其他选项可以在这里添加
        }
      } else if (!result.url) {
        // 如果还没有 URL，这可能是 URL (有些 curl 命令可能没有引号)
        result.url = token.replace(/^['"]|['"]$/g, "");
      }
    }
    
    return result;
  }

  // 转义字符串用于 Python 代码
  function escapeForPythonString(str, delimiter = '"') {
    // 在 Python 字符串中，反斜杠需要转义
    let escaped = str.replace(/\\/g, '\\\\');
    
    // 根据分隔符类型转义引号
    if (delimiter === '"""') {
      // 三重双引号：需要转义内部的三重双引号序列
      // 将 """ 替换为 \"\"\" (在三重引号中，\" 产生字面双引号)
      escaped = escaped.replace(/"""/g, '\\"\\"\\"');
      return escaped;
    } else if (delimiter === "'''") {
      // 三重单引号：需要转义内部的三重单引号序列
      escaped = escaped.replace(/'''/g, "\\'\\'\\'");
      return escaped;
    } else if (delimiter === "'") {
      // 单引号：转义单引号
      escaped = escaped.replace(/'/g, "\\'");
      return escaped;
    } else {
      // 双引号：转义双引号
      escaped = escaped.replace(/"/g, '\\"');
      return escaped;
    }
  }

  // 将解析结果格式化为 Python 代码
  function formatPythonCode(result) {
    let code = "";

    code += `URL: str = "${escapeForPythonString(result.url, '"')}"\n\n`;

    if (Object.keys(result.cookies).length > 0) {
      code += "COOKIES: dict[str, str] = {\n";
      for (const [name, value] of Object.entries(result.cookies)) {
        code += `    "${name}": "${escapeForPythonString(value, '"')}",\n`;
      }
      code += "}\n\n";
    } else {
      code += "COOKIES: dict[str, str] = {}\n";
    }

    if (Object.keys(result.headers).length > 0) {
      code += "HEADERS: dict[str, str] = {\n";
      for (const [name, value] of Object.entries(result.headers)) {
        const escapedValue = escapeForPythonString(value, '"');
        code += `    "${name}": "${escapedValue}",\n`;
      }
      code += "}\n\n";
    } else {
      code += "HEADERS: dict[str, str] = {}\n";
    }

    if (result.data) {
      // 选择合适的三重引号分隔符
      // 优先使用 """，如果数据包含 """，则使用 '''
      // 如果数据同时包含 """ 和 '''，使用 """ 并转义 """
      let delimiter = '"""';
      if (result.data.includes('"""') && !result.data.includes("'''")) {
        delimiter = "'''";
      }
      // 对数据进行转义处理
      const escapedData = escapeForPythonString(result.data, delimiter);
      code += `DATA: str = ${delimiter}${escapedData}${delimiter}\n`;
    } else {
      code += 'DATA: str = """"""\n';
    }

    return code;
  }

  // 转换 curl 的主函数
  function convertCurl() {
    const curlInput = document.getElementById("curl-input");
    const pythonOutput = document.getElementById("python-output");

    if (!curlInput || !pythonOutput) return;

    const curlCommand = curlInput.value.trim();

    if (!curlCommand) {
      pythonOutput.value = "请输入 curl 命令";
      return;
    }

    if (!curlCommand.startsWith("curl")) {
      pythonOutput.value = '错误: 请输入有效的 curl 命令（以 "curl" 开头）';
      return;
    }

    try {
      const parsed = parseCurl(curlCommand);
      const pythonCode = formatPythonCode(parsed);
      pythonOutput.value = pythonCode;
    } catch (error) {
      pythonOutput.value = `解析错误: ${error.message}\n\n请确保 curl 命令格式正确。`;
    }
  }

  // 初始化工具
  const curlInput = document.getElementById("curl-input");
  const pythonOutput = document.getElementById("python-output");
  const convertBtn = document.getElementById("convert-btn");
  const clearBtn = document.getElementById("clear-btn");
  const copyBtn = document.getElementById("copy-btn");
  const copyStatus = document.getElementById("copy-status");

  if (!curlInput || !pythonOutput || !convertBtn) return;
  if (curlInput.dataset.initialized === "true") return;
  curlInput.dataset.initialized = "true";

  clearBtn.addEventListener("click", function () {
    curlInput.value = "";
    pythonOutput.value = "";
    if (copyStatus) copyStatus.textContent = "";
  });

  convertBtn.addEventListener("click", convertCurl);

  copyBtn.addEventListener("click", function () {
    if (!pythonOutput.value.trim()) {
      if (copyStatus) {
        copyStatus.textContent = "没有可复制的内容";
        copyStatus.style.color = "var(--btn-content)";
      }
      return;
    }

    pythonOutput.select();
    pythonOutput.setSelectionRange(0, 99999);

    try {
      const successful = document.execCommand("copy");
      if (copyStatus) {
        if (successful) {
          copyStatus.textContent = "代码已复制到剪贴板！";
          copyStatus.style.color = "var(--primary)";
        } else {
          copyStatus.textContent = "复制失败，请手动选择并复制";
          copyStatus.style.color = "var(--btn-content)";
        }
      }
    } catch (err) {
      if (copyStatus) {
        copyStatus.textContent = "复制失败，请手动选择并复制";
        copyStatus.style.color = "var(--btn-content)";
      }
    }
  });
})();
</script>

<style>
#convert-btn:hover {
  background-color: var(--btn-regular-bg-hover) !important;
}
#clear-btn:hover {
  background-color: var(--btn-regular-bg-active) !important;
}
#copy-btn:hover {
  background-color: var(--btn-regular-bg-hover) !important;
}
</style>
