# tessera

面向平铺 wayland compositor 的统一会话设置层。

你是否在 NixOS 内维护了多个 compositor 的配置？你是否为了保持按键的一致性，不得
不写多个配置？tessera 提供了一套通用接口，只需声明一次，就能将你的配置分发到不同
的 compositor 中。

## 快速上手

在 flake.nix 中加入本项目的 flake inputs，然后编写 home manager 模块。

```nix
{
  imports = [ inputs.tessera.homeModules.default ];

  tessera.niri.enable = true;
  tessera.umbriel.enable = true;

  tessera.settings.keybinding = {
    "Mod+Q".title = "Close Window";
    "Mod+Q".actions.close-window = { };
    "Mod+N".actions.focus-workspace = ctx: ctx.workspace.empty.id;
  };
}
```

技术细节请让你的 LLM 阅读源代码说给你听。

## 理念

不同的 compositor 拥有不同的能力。tessera 提供它们的**最大子集**，而那些只有某个
特定 compositer 实现的功能，则被放弃，留给你使用 compositor 提供的 `include` 机
制，自行将配置合并。

同时 compositor 会提供一些特定的常数。例如，niri 支持最多 255 个
workspace，umbriel 只支持 64 个。为了跳转到最后一个 workspace，我们的做法是提供
了 `ctx` 作为接口，可以在 `ctx` 获得被 compositor 所定义的常量。

## 支持的 Compositors

- umbriel
- niri

更多 compositors 敬请 PR
