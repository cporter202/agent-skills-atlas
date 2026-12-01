# Developer tools · Dw

[← Back](../../titles-d.md) · [Category index](../../README.md) · [Search on Atlas](https://agentskillsatlas.com/skills/?category=tools&lang=all)

| Skill on Atlas | What it does | Author | Language |
| --- | --- | --- | --- |
| [Dwy Mirror Source](https://agentskillsatlas.com/skill/?id=51f3393a7dcbc59a229f076b) | 国内镜像源加速配置检查与修复&#58;扫描 pip&#47;uv&#47;poetry&#47;npm&#47;pnpm&#47;yarn&#47;Docker&#47;Go&#47;Cargo&#47;Maven&#47;Gradle&#47;Homebrew&#47;Flutter 等 13 类工具的用户级和项目级配置&#44;识别使用境外默认源或缺失配置的项&#44;提供阿里云&#47;清华&#47;中科大镜像源切换。触发条件&#58;用户说&#39;检查镜像源&#39;、&#39;配置加速&#39;、&#39;换镜像源&#39;、&#39;mirror 检查&#39;、&#39;安装慢&#39;、&#39;下载慢&#39; 时。 | danweiyuancircle | Chinese |
| [Dwy Publish](https://agentskillsatlas.com/skill/?id=58e8e9059296e53908d0edb8) | 发版&#47;部署编排器。触发条件&#58;用户说&#92;&#34;发版&#92;&#34;&#92;&#34;部署&#92;&#34;&#92;&#34;发布上线&#92;&#34;&#92;&#34;release&#92;&#34;&#92;&#34;publish&#92;&#34;&#92;&#34;走发版流程&#92;&#34;时。按应用目录确认发布方式并缓存&#44;串起定版本→changelog→安全检查→build&#47;发布→监控→通知。版本号决策单独走 dwy&#45;semver&#44;GA 打包走 dwy&#45;github&#45;action&#45;publish&#44;发布前安全检查走 dwy&#45;sdk&#45;spec——本 skill 负责编排&#44;按路径主动调它们。 | danweiyuancircle | Chinese |
| [Dwy SDK Spec](https://agentskillsatlas.com/skill/?id=bcc883986cad43b08d3b9bc4) | 通用 SDK 发布前安全检查——任何 SDK 对外发布&#40;PyPI &#47; npm &#47; 私有源 &#47; 直接交付&#44;渠道不限&#41;前都应先过这一关。查三类风险&#58;1接口注释是否泄露后端实现&#40;内网域名、数据库表名、Redis key、内部服务名、员工邮箱、JIRA 链接、SQL 语句&#41;&#59;2商业版 SDK 源码是否被保护&#40;Python 用 Cython 编译 &#46;so、JS 用 tsup&#47;rollup minify &#43; files 白名单&#41;&#59;3发布产物是否夹带隐藏敏感文件&#40;&#46;py 源码 &#47;… | danweiyuancircle | Chinese |

[← Back](../../titles-d.md) · [Category index](../../README.md) · [Search on Atlas](https://agentskillsatlas.com/skills/?category=tools&lang=all)
