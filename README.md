================================================================
  ZombieHearing - 丧尸纯听觉索敌系统
  Pure Hearing-Based Zombie Targeting System
================================================================

工程 / Project      : E:\ue项目\lastserum 5.4 (lastserum.uproject)
引擎 / Engine       : Unreal Engine 5.4.4
C++ 模块 / Module   : lastserum (Source/lastserum/ZombieHearing/)
资产目录 / Assets   : /Game/ZombieHearing/ (Content/ZombieHearing/)
备份日期 / Backup   : 2026-12-17
文件总数 / Files    : 26 个 (Content 7 / Source 12 / Docs 2 / Binaries 4 / uproject 1)
完整性 / Integrity  : 全部文件已通过 MANIFEST.txt 中的字节数与 SHA256 校验


----------------------------------------------------------------
一、中文介绍
----------------------------------------------------------------

基于 Unreal Engine 5.4 的丧尸 AI 系统：丧尸没有视觉，唯一的感官是听觉。
系统不使用引擎自带的视觉感知或 AI Perception，所有感知都来自自研的噪音事件系统。

当玩家（或枪声、开门、投掷物等任何来源）发出声音时，听力范围内的丧尸会
接收到噪音事件，寻路前往声源调查，到达后左右张望一段时间，然后回到空闲状态。

状态循环：
  Idle（空闲）-> 听到噪音 -> Investigating（前往声源）
              -> Searching（在声源处左右张望）-> Idle

听觉判定：
  可听半径 = min(噪音最大传播距离, 丧尸听觉范围) x 响度
  隔墙时可听半径再乘以遮挡系数（默认 0.35），距离非常近仍能听到。

特性：
  - 两类丧尸：普通怪（1200cm）与精英怪（2500cm），参数在各自控制器蓝图中调整
  - 全局听觉子系统 UZombieHearingSubsystem：监听者注册、噪音广播、可选同伴告警
  - 玩家噪音自动采样：蹲伏 0.3 / 行走 0.6 / 奔跑 1.0 / 落地 0.8，无需改玩家蓝图
  - 蓝图噪音接口：EmitNoise(Location, Loudness, MaxRange, Instigator)
  - 调试可视化：游戏内绘制听觉范围圈、目标连线与状态文字
  - 演示地图与自检：附带演示关卡和 -HearingSelfTest 命令行检测
  - 零侵入：新蓝图继承现有角色，原有 ALS 僵尸资产与 AI 控制器未做改动

当前范围：核心链路「听到声音 -> 前往声源 -> 到达检查」已完整实现；
暂不含视觉、攻击、伤害和行为树，扩展方向见 Docs/ 文档。


----------------------------------------------------------------
二、English
----------------------------------------------------------------

A zombie AI system for Unreal Engine 5.4: zombies have no sight -
hearing is their only sense. It does not use the engine's sight
perception or AI Perception; all perception comes from a custom
noise-event system.

When the player (or any source such as gunshots, doors, or thrown
objects) makes a sound, zombies within hearing range receive the noise
event, pathfind to its location, look around, and return to idle.

State loop:
  Idle -> hears a noise -> Investigating (move to the source)
       -> Searching (look around) -> Idle

Hearing rule:
  audible radius = min(noise max range, zombie hearing range) x loudness
  If a wall blocks the sound, the radius is scaled by an occlusion
  factor (default 0.35), so very close noises are still heard.

Features:
  - Two zombie types: Normal (1200 cm) and Elite (2500 cm), tunable
    in their own controller Blueprints
  - Global hearing subsystem UZombieHearingSubsystem: listener
    registration, noise broadcast, optional group alert sharing
  - Automatic player noise sampling: crouch 0.3 / walk 0.6 / run 1.0 /
    landing 0.8 - no player Blueprint changes needed
  - Blueprint noise API: EmitNoise(Location, Loudness, MaxRange, Instigator)
  - Debug visualization: hearing-radius circles, target lines, state text
  - Demo map & self-test: demo level plus a -HearingSelfTest check
  - Non-invasive: new Blueprints inherit from the existing character;
    existing ALS zombie assets and AI controller are untouched

Current scope: the core "hear -> go to source -> investigate" loop is
complete. Vision, attacks, damage, and Behavior Trees are not included
yet; see Docs/ for extension points.


----------------------------------------------------------------
三、仓库内容（对应 MANIFEST.txt）
----------------------------------------------------------------

  Content/ZombieHearing/
    BP_ZombieHearing_Normal / Elite              丧尸角色蓝图（普通 / 精英）
    BP_HearingZombieController_Normal / Elite    听觉 AI 控制器蓝图
    DA_PlayerNoiseProfile                        玩家噪音配置 DataAsset
    Demo/LS_ZombieHearingDemo.umap               演示地图
    README_ZombieHearing.txt                     系统使用说明
  Source/
    lastserum.Target.cs / lastserumEditor.Target.cs
    lastserum/lastserum.Build.cs / lastserum.cpp
    lastserum/ZombieHearing/
      ZombieHearingTypes.h                       状态枚举、噪音结构
      ZombieHearingSubsystem.h/.cpp              全局听觉子系统
      HearingZombieController.h/.cpp             丧尸 AI 控制器
      ZombieHearingNoiseProfile.h                玩家噪音配置类型
      ZombieHearingLibrary.h/.cpp                蓝图函数库 EmitNoise
  Docs/
    ZombieHearing_系统完整说明.md / .docx         完整说明文档（设计、参数、用法、恢复）
  Binaries/Win64/                                UE 5.4 预编译模块产物
  lastserum.uproject                             工程文件
  MANIFEST.txt                                   备份清单（路径 | 字节数 | SHA256）


----------------------------------------------------------------
四、使用与验证（摘自 MANIFEST.txt / 系统说明）
----------------------------------------------------------------

  恢复步骤：
    1) 关闭 Unreal Editor 与 Visual Studio。
    2) 解压到工程根目录覆盖（至少覆盖 Content/ZombieHearing、Source、Binaries/Win64）。
    3) lastserum.uproject 如当前工程新增过其它插件/模块则不要直接覆盖，
       仅确认含 Modules -> lastserum 节点。
    4) 用 UE 5.4 打开工程；若提示重新编译模块，按 Docs 文档 10.3 节编译。
    5) 验证：打开 /Game/ZombieHearing/Demo/LS_ZombieHearingDemo，
       点击 Play 走动引怪，或使用 -HearingSelfTest 命令行自检。

  命令行自检：
    UnrealEditor.exe "<工程>/lastserum.uproject" \
      /Game/ZombieHearing/Demo/LS_ZombieHearingDemo -game -HearingSelfTest

  文件完整性校验：
    MANIFEST.txt 的「文件清单」一节列出每个文件的字节数与 SHA256，
    可用 certutil -hashfile <文件> SHA256 逐一核对。
