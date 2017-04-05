## 最终效果

![](https://github.com/zhitaocai/AccessibilityDispatcher/blob/master/static/gif/auto_install_apk_untill_finish.gif) ![](https://github.com/zhitaocai/AccessibilityDispatcher/blob/master/static/gif/auto_install_apk_untill_open.gif)

![](https://github.com/zhitaocai/AccessibilityDispatcher/blob/master/static/gif/auto_uninstall_apk.gif) ![](https://github.com/zhitaocai/AccessibilityDispatcher/blob/master/static/gif/auto_uninstall_apk_reject.gif)

## FEATURE

* 支持 **原生Androdi [4.4.4 - 7.0.0]** 自动安装Apk，卸载/防卸载App
* 加入文字模糊搜索，在一定程度上支持其他系统完成 **自动安装Apk** 

## USAGE

### 完成基本配置

* [基本配置教程](https://github.com/zhitaocai/AccessibilityDispatcher/wiki/%E5%9F%BA%E6%9C%AC%E9%85%8D%E7%BD%AE)

<a name="auto-install-apk" id="auto-install-apk"></a>
### 自动安装APK

```java
private void installApk() {
	
	Context applicationContext;
	
	String apkName = "";
	int action = ApkInstallTarget.ACTION_AUTO_INSTALL | ApkInstallTarget.ACTION_WAIT_INSTALLING |
	             ApkInstallTarget.ACTION_CLICK_FINISH;
	
	File apkFile = new File("/sdcard/yourapkfile.apk");
	// 安装之前配置自动点击行为
	ApkInstallHelper.getInstance()
	                .setTarget(new ApkInstallTarget.Builder().setAppName(apkName).setAction(action).build())
	                .setCallBack(new OnApkInstallCallBack() {
		                @Override
		                public void onApkInstallBtnClick(ApkInstallTarget target) {
			                toast("%1$tH:%1$tM:%1$tS 点击了\"下一步/安装\"按钮", System.currentTimeMillis());
		                }
		
		                @Override
		                public void onApkInstalling(ApkInstallTarget target) {
			                toast("%1$tH:%1$tM:%1$tS 安装中", System.currentTimeMillis());
		                }
		
		                @Override
		                public void onApkInstallFinish(ApkInstallTarget target) {
			                toast("%1$tH:%1$tM:%1$tS 点击了安装完成界面中的\"完成\"", System.currentTimeMillis());
		                }
		
		                @Override
		                public void onApkInstallLaunch(ApkInstallTarget target) {
			                toast("%1$tH:%1$tM:%1$tS 点击了安装完成界面中的\"打开\"", System.currentTimeMillis());
		                }
		
		                @Override
		                public void onApkUninstallConfirm(ApkInstallTarget target) {
			                toast("%1$tH:%1$tM:%1$tS 点击了卸载界面中的\"确认\"", System.currentTimeMillis());
		                }
		
		                @Override
		                public void onApkUninstallCancel(ApkInstallTarget target) {
			                toast("%1$tH:%1$tM:%1$tS 点击了卸载界面中的\"取消\"", System.currentTimeMillis());
		                }
	                })
	                .setEnable(true)
	                .active();
	
	Intent intent = new Intent(Intent.ACTION_VIEW);
	Uri uri;
	if (Build.VERSION.SDK_INT >= Build.VERSION_CODES.N) {
		uri = FileProvider.getUriForFile(applicationContext, BuildConfig.APPLICATION_ID + ".fileprovider", apkFile);
		intent.addFlags(Intent.FLAG_GRANT_READ_URI_PERMISSION);
	} else {
		uri = Uri.fromFile(apkFile);
	}
	intent.setDataAndType(uri, "application/vnd.android.package-archive");
	startActivityForResult(intent, REQ_APK_INSTALL);
}

@Override
public void onActivityResult(int requestCode, int resultCode, Intent data) {
	super.onActivityResult(requestCode, resultCode, data);
	switch (requestCode) {
	case REQ_SECURITY_UNKNOWN_SOURCES:
		SecurityHelper.getInstance().reset().active();
		break;
	default:
		break;
	}
}
```

### 自动卸载APK

大致使用过程参照上文 [自动安装APK](#auto-install-apk) 这里只列关键部分

```java
ApkInstallHelper.getInstance()
                .setTarget(new ApkInstallTarget.Builder().setAppName(TEST_APP_NAME)
                                                         .setAction(ApkInstallTarget.ACTION_AUTO_DELETE)
                                                         .build())
                .setCallBack(new OnApkInstallCallBackAdapter() {
	
	                /**
	                 * 点击了apk卸载界面中"确认"按钮
	                 *
	                 * @param target 目标应用
	                 */
	                @Override
	                public void onApkUninstallConfirm(ApkInstallTarget target) {
		                toast("%1$tH:%1$tM:%1$tS 点击了卸载界面中的\"确定\"", System.currentTimeMillis());
	                }
                })
                .setEnable(true)
                .active();

Uri uri = Uri.parse("package:" + TEST_APP_PKG_NAME);
Intent intent = new Intent(Intent.ACTION_DELETE, uri);
startActivityForResult(intent, REQ_APK_INSTALL);
```