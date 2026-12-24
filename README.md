# 安卓 APK 统一重签名代码

复制下方代码块（点击代码块右上角复制图标），粘贴到 `.github/workflows/xxx.yml` 文件中“编译完成后、上传安装包之前”的位置。

```yaml
      - name: 使用我的固定密钥统一重签名
        run: |
          echo "${{ secrets.SIGN_KEYSTORE_BASE64 }}" | base64 -d > /tmp/my-key.jks
          BUILD_TOOLS=$(ls -d $ANDROID_HOME/build-tools/* | sort -V | tail -n 1)
          
          # 自动查找编译生成的所有 apk 文件（排除无关的测试包）并重签名
          find . -type f -name "*.apk" ! -name "*androidTest*" | while read apk; do
            echo "正在处理: $apk"
            "$BUILD_TOOLS/zipalign" -p -f 4 "$apk" "${apk}.aligned"
            mv "${apk}.aligned" "$apk"
            "$BUILD_TOOLS/apksigner" sign \
              --ks /tmp/my-key.jks \
              --ks-pass "pass:${{ secrets.SIGN_KEYSTORE_PASS }}" \
              --ks-key-alias "${{ secrets.SIGN_KEY_ALIAS }}" \
              --key-pass "pass:${{ secrets.SIGN_KEY_PASS }}" \
              "$apk"
          done
          rm -f /tmp/my-key.jks
```
