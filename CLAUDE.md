# CLAUDE.md - AI Assistant Guide for ArchitectureDesigns Repository

## Repository Overview

This is a **documentation repository** containing classic technical architecture documents, presentations, and papers from major internet companies worldwide. It serves as a learning resource for software architects, engineers, and technology professionals interested in large-scale system design.

**Key Characteristics:**
- No source code - purely documentation/educational materials
- Contains PDFs, PPTs, Word docs, and other presentation formats
- Bilingual content (Chinese and English)
- Materials span from ~2006 to 2017
- Focus on distributed systems, high availability, and internet-scale architectures

## Directory Structure

### Company-Specific Architecture Documents (Numbered Directories)

| Directory | Description |
|-----------|-------------|
| `1.Google.Facebook.eBay.Amazon/` | Architecture documents from major US tech companies |
| `2.微博架构/` | Sina Weibo (Chinese Twitter) architecture documents |
| `3.百度架构/` | Baidu search engine architecture documents |
| `4.淘宝-阿里技术架构/` | Taobao/Alibaba e-commerce architecture (git submodule) |
| `5.微信-腾讯技术架构/` | WeChat/Tencent architecture (git submodule) |
| `6.美团-点评技术架构/` | Meituan-Dianping delivery platform architecture (git submodule) |
| `7.网易.技术架构/` | NetEase gaming/cloud architecture documents |

### Topic-Based Architecture Documents (Lettered Directories)

| Directory | Description |
|-----------|-------------|
| `A.分布式数据库-数据平台-NoSQL/` | Distributed databases, data platforms, NoSQL systems |
| `A.分布式文件系统-缓存/` | Distributed file systems and caching (Redis, GlusterFS) |
| `A.分布式系统-高可用/` | Distributed systems and high availability patterns |
| `B.基础架构-Docker-容器架构/` | Docker, Kubernetes, container orchestration |
| `B.基础架构-FrontEnd/` | Frontend architecture and web technologies |
| `B.基础架构-及时通讯-语音-视频/` | Instant messaging, voice, and video systems |
| `B.基础架构-日志系统/` | Logging infrastructure and systems |
| `B.基础架构-消息队列/` | Message queues (Kafka, RabbitMQ) |
| `C.运维架构-安全/` | Operations architecture and security |
| `C.运维架构-自动化运维DevOps/` | DevOps and automation |
| `D.机器学习-人工智能/` | Machine learning and AI systems |
| `E.互联网公司-架构演进/` | Internet company architecture evolution |
| `F.10 papers for architect/` | Essential papers for software architects |
| `F.10 papers for programmer/` | Essential papers for programmers |
| `G.编程语言/` | Programming languages (Erlang, Go, Lua, Haskell) |
| `H.团队与产品/` | Team management and product development |
| `I.性能优化/` | Performance optimization techniques |
| `K.金融-支付/` | Financial systems and payment architecture |
| `其他/` | Miscellaneous documents |

## Git Submodules

Three directories are git submodules linking to separate repositories:

```
4.淘宝-阿里技术架构 -> https://github.com/davideuler/architecture.taobao-alibaba.git
5.微信-腾讯技术架构 -> https://github.com/davideuler/architecture.wechat-tencent.git
6.美团-点评技术架构 -> https://github.com/davideuler/architecture.meituan-dianping.git
```

To initialize submodules after cloning:
```bash
git submodule update --init --recursive
```

## Key Documents by Topic

### Distributed Systems
- `amazon_dynamo_sosp2007.pdf` - Amazon's Dynamo paper (foundational NoSQL)
- `paxos的直观解释.pdf` - Intuitive explanation of Paxos consensus
- Harvest, Yield, and Scalable Tolerant Systems (in `F.10 papers for architect/`)

### Architecture Fundamentals
- `An Introduction to Software Architecture.pdf`
- `Big Ball of Mud.pdf` - Classic anti-pattern paper
- `No Silver Bullet Essence and Accidents of Software Engineering.pdf`

### Large-Scale Web Systems
- eBay architecture series (2006-2011 evolution)
- Facebook engineering and caching practices
- Google large-scale deep learning infrastructure

## Conventions for AI Assistants

### When Working With This Repository

1. **Content Type Awareness**: This repository contains only documentation files (PDFs, PPTs, etc.), not source code. Do not attempt to:
   - Run tests or build processes
   - Execute code analysis
   - Modify binary/document files

2. **Language Handling**: Many documents and directory names are in Chinese. When referencing:
   - Use the original Chinese directory names in paths
   - Provide English translations when helpful for context

3. **File Access**: PDFs and other binary documents cannot be directly read as text. When users ask about specific document contents, acknowledge this limitation and suggest they open the file with appropriate software.

4. **Contribution Guidance**: Per the README, contributions are welcome via:
   - Pull Requests with new architecture documents
   - GitHub Issues with links to classic architecture resources

### Common User Requests

| Request Type | Recommended Approach |
|--------------|---------------------|
| "What documents cover X topic?" | Search directory names and file names for relevant keywords |
| "Summarize this PDF" | Explain that PDFs cannot be read directly; suggest external tools |
| "Add a new document" | Guide on creating PR with document in appropriate directory |
| "Find company X's architecture" | Check numbered directories first, then topic directories |

### Directory Naming Convention

- **Numbered prefixes (1-7)**: Company-specific collections
- **Letter prefixes (A-K)**: Topic-based categorization
- Documents from numbered directories are NOT duplicated in lettered directories

## Development Workflow

Since this is a documentation repository:

1. **Adding Documents**:
   - Place in the most appropriate directory by company or topic
   - Use descriptive filenames (include company name, year, topic)
   - Avoid duplicating documents across directories

2. **Updating Submodules**:
   ```bash
   git submodule update --remote
   ```

3. **Branch Naming**: Feature branches should follow `claude/` prefix convention for AI-assisted changes

## Related Resources

- [Backend Architect Technology Atlas](https://github.com/xingshaocheng/architect-awesome)
- [Tencent Open Source](https://github.com/Tencent/)
- [Alibaba Open Source](https://github.com/alibaba)
- [Meituan-Dianping Open Source](https://github.com/meituan-dianping)
- [Baidu Open Source](https://github.com/baidu)
- [Qihoo 360 Open Source](https://github.com/qihoo360)

## Repository Metadata

- **Primary Language**: Chinese (with significant English content)
- **Document Formats**: PDF, PPT, PPTX, DOC, DOCX, EPUB, TXT
- **Time Period Covered**: ~2006-2017
- **Main Topics**: Internet architecture, distributed systems, high availability, DevOps, machine learning
