# 申请key

Document Manager 需要通过 SOLIDWORKS customer portal[](https://customerportal.solidworks.com/) 来申请许可。

1. 登录到用户门户
2. 点击 **My Support section** -> **API Support**.

![custom-portal-dashboard](https://github.com/weianweigan/SolidworksSVN/assets/25452811/1e5b87c4-345e-4d11-b5a1-e7c7038cbe4f)

3. 选择 **Document Manager Key Request link**

![doc-mgr-key-request](https://github.com/weianweigan/SolidworksSVN/assets/25452811/a3ca6e2d-f7a7-44f3-a227-ccd021eaec91)

4. 选择重新发送已经存在的key还是生成新的key

![doc-mgr-key-options](https://github.com/weianweigan/SolidworksSVN/assets/25452811/9c34b2dc-66ad-405c-bd78-4f69d50e919b)

5. 填写申请表并选择您软件所需的功能（请参阅“支持的功能”部分以选择正确的功能）

![dm-functionality](https://github.com/weianweigan/SolidworksSVN/assets/25452811/e86072c5-00d2-41e6-8d55-13ab6a5f6e0b)

通常需要几个工作日来生成密钥。生成后，将通过电子邮件发送。密钥的生成格式如下：

> CompanyName:swdocmgr_general-00000-{31 times},swdocmgr_previews-00000-{31 times},swdocmgr_dimxpert-00000-{31 times},swdocmgr_geometry-00000-{31 times},swdocmgr_xml-00000-{31 times},swdocmgr_tessellation-00000-{31 times}

如果调用不属于已生成许可证的组的 API，则会抛出以下异常。

> 类未获得使用许可（来自 HRESULT 的异常: 0x80040112）