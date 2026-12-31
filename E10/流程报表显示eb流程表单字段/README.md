# 流程报表显示eb流程表单字段

## 功能说明

### 标准功能不足

标准功能中流程报表，如果查看的是 e-builder 的流程报表，则不会显示 eb 表单字段，在自定义列中和搜索条件中都没有显示表单字段，只有流程的标准字段

![](files/Pasted%20image%2020261230182019.png)


![](files/Pasted%20image%2020261230182319.png)

### 增加支持显示 eb 表单字段以及表单字段条件

**eb流程报表增加显示表单字段**

自定义列中可选择 eb 表单字段，包括主表和明细表字段，勾选后显示在报表列中

![](files/Pasted%20image%2020261231165229.png)

**搜索条件中增加eb表单字段条件**

搜索条件中的其它条件中，可选择 eb 表单字段作为条件，与非 eb 流程的其它条件选择表单字段一致

![](files/Pasted%20image%2020261231165355.png)

## 资源

ecode 应用：
[EB流程报表字段展示%20(4).zip](files/EB流程报表字段展示%20(4).zip)

后端 jar包：
![](files/secondev-liuzhou-common-1.0.0.jar)

![](files/secondev-hnweaver-common-features-1.0.0.jar)

![](files/weaver-openapi-sdk-10.0.2409.01.jar)

## 部署方法

1. 进入系统页面： /ecode/monitor/loom/thirdJar ，在此页面中的第三方依赖管理菜单中，点击上传按钮，把上面的 3 个 jar 包作为第三方依赖导入到系统中，导入后重启二开服务
2. 进入 ecode 页面，页面地址： /ecode ，在页面中进入一个项目，或者创建一个项目，进入项目页面后，在上方菜单中选择导入，导上方给出的 ecode 应用，然后将此 ecode 应用发布