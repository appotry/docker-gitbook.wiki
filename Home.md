Welcome to the docker-gitbook wiki!

## gitbook-cli 的行为设计

`gitbook-cli` 在运行时的顺序如下：

1.  **看当前项目是否安装了 `gitbook`**（即 `node_modules/gitbook`）；
    
2.  如果没有，看你是否设置了 `GITBOOK_VERSION` 环境变量；
    
3.  如果都没有，它会：
    
    *   自动下载最新版本（通常是 `3.2.3`）
        
    *   存在 `~/.gitbook/versions/X.X.X/` 目录中
        
    *   使用下载的版本运行