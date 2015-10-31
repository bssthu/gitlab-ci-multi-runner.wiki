在网速极慢，或网络按流量计费的情况下，允许修改 ```config.toml```，令```disable_pull = true```，
这样，当需要的 docker 的同名镜像在本地存在时，跳过检查，直接使用。

仍建议定期执行 ```docker pull```。

详见[高级设置选项](https://github.com/bssthu/gitlab-ci-multi-runner/blob/master/docs/configuration/advanced-configuration.md)。