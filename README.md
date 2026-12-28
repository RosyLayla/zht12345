# JUnit 单元测试课堂演示项目

这是一个使用 **JUnit 4 + Maven** 编写的简单计算器测试项目，可用于演示 GitLab CI/CD 或 Jenkins 自动构建、自动执行单元测试和生成测试报告。

## 一、项目结构

```text
junit-demo/
├── pom.xml
├── .gitlab-ci.yml
├── Jenkinsfile
├── README.md
└── src/
    ├── main/
    │   └── java/
    │       └── com/example/Calculator.java
    └── test/
        └── java/
            └── com/example/CalculatorTest.java
```

## 二、本地运行

要求安装：

- JDK 8 或以上版本
- Maven 3.6 或以上版本

检查环境：

```bash
java -version
mvn -v
```

进入项目目录执行：

```bash
mvn clean test
```

预期结果中应出现：

```text
Tests run: 6, Failures: 0, Errors: 0, Skipped: 0
BUILD SUCCESS
```

如果使用 IntelliJ IDEA：

1. 选择 `File → Open`，打开 `junit-demo` 文件夹。
2. 等待 IDEA 自动导入 Maven 依赖。
3. 打开 `CalculatorTest.java`。
4. 点击类名左侧的绿色三角形，选择 `Run 'CalculatorTest'`。

## 三、推送到 GitLab 并运行 GitLab CI/CD

1. 在 GitLab 中新建一个空项目，例如 `junit-demo`。
2. 在项目目录中执行：

```bash
git init
git add .
git commit -m "Add JUnit calculator demo"
git branch -M main
git remote add origin http://你的GitLab地址/用户名/junit-demo.git
git push -u origin main
```

如果 GitLab 默认分支是 `master`，最后一行可改为：

```bash
git push -u origin master
```

3. 推送成功后，在 GitLab 左侧菜单进入：

```text
Build → Pipelines
```

4. 可以看到 `build-job` 和 `test-job` 两个阶段。
5. 点击 `test-job`，日志中应能看到 `mvn test` 的执行结果。
6. 测试报告可在流水线页面的 **Tests** 或测试报告区域查看。

## 四、使用 Jenkins 运行

### 1. 新建流水线任务

1. Jenkins 首页点击 **New Item**。
2. 输入任务名称，例如 `junit-demo`。
3. 选择 **Pipeline**，点击 **OK**。

### 2. 配置代码仓库

在任务配置页找到 **Pipeline**：

1. `Definition` 选择 `Pipeline script from SCM`。
2. `SCM` 选择 `Git`。
3. 填写仓库地址，例如：

```text
http://你的GitLab地址/用户名/junit-demo.git
```

4. 如果仓库是私有的，在 `Credentials` 中添加 GitLab 账号密码或 Token。
5. `Branch Specifier` 填写：

```text
*/main
```

如果默认分支是 `master`，则填写：

```text
*/master
```

6. `Script Path` 保持为：

```text
Jenkinsfile
```

7. 点击 **Save**。

### 3. 执行构建

进入任务页面，点击 **Build Now**。构建完成后：

- 点击构建编号查看控制台输出。
- 控制台应显示 `Tests run: 6, Failures: 0, Errors: 0, Skipped: 0`。
- 如果安装了 JUnit 插件，构建页面会显示测试结果和测试趋势图。

如果 Jenkins 提示找不到 `mvn`，进入：

```text
Manage Jenkins → Global Tool Configuration → Maven
```

添加一个 Maven 安装，并在 `Jenkinsfile` 中使用对应的工具名称。

## 五、可以写进实验报告的内容

本项目使用 JUnit 4 对计算器的加法、减法、乘法、除法和除零异常进行测试，共编写 6 个测试方法，覆盖正常输入、负数输入、小数结果和非法参数等情况。

代码推送到 GitLab 后，GitLab CI/CD 会自动执行 Maven 编译和单元测试，并生成 JUnit 测试报告。使用 Jenkins 时，通过 `Jenkinsfile` 定义检出代码、编译、执行测试和收集测试结果的流水线。
