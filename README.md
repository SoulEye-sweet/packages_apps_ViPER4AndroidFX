## ViPER4Android FX

Integrate V4A by completing these three steps:

1.  **Build System:** Add the config to **`device.mk`**:

    ```makefile
    $(call inherit-product, packages/apps/ViPER4AndroidFX/config.mk)
    ```

2.  **Audio Effects:** Add these lines to the `<libraries>` block in **`audio_effects.xml`** (`/vendor/etc/` or `/etc/`):

    ```xml
    <library name="v4a_aidl" path="libv4a_aidl.so"/>
    <effect name="v4a_standard_aidl" library="v4a_aidl" uuid="90380da3-8536-4744-a6a3-5731970e640f" type="7261676f-6d75-7369-6364-28e2fd3ac39e"/>
    ```

33.  **SELinux Policy:** Add these rules to your device tree's `sepolicy/vendor/` directory, split by domain.


    **`hal_audio_default.te`**

    ```te
    allow hal_audio_default hal_audio_default:process { execmem };
    allow hal_audio_default shell_data_file dir { search read open getattr write add_name remove_name rename };
    allow hal_audio_default shell_data_file file { read write create open getattr setattr unlink rename map };
    ```

    **`mtk_hal_audio.te`**

    ```te
    allow mtk_hal_audio shell_data_file dir { search read open getattr write add_name remove_name rename };
    allow mtk_hal_audio shell_data_file file { read write create open getattr setattr unlink rename map };
    ```

    **`untrusted_app.te`**

    ```te
    allow untrusted_app shell_data_file dir { search read open getattr };
    allow untrusted_app shell_data_file file { read write open getattr map };
    ```