# 孫敬峰 ポートフォリオ

## プロフィール

**専門分野**: Unityゲーム開発

**プログラミング言語**: C#（実務経験あり）, C++, Python, TypeScript/JavaScript, Rust

**メインエンジン**: Unity (6000.x / 2020.3+)

**サブエンジン**: Unreal Engine 5.7

**設計思想**: MVVM, ECS/DOTS, サービス指向設計

---

## スキルセット

| カテゴリ | スキル |
|----------|--------|
| **ゲームプログラミング** | ゲームプレイシステム、AI（ML-Agents、Behavior Trees）、物理、アニメーション |
| **アーキテクチャ** | MVVMパターン、ECS/DOTS、ServiceLocator、依存性注入 |
| **マルチプレイヤー** | Unity Netcode、ロビー/マッチメイキング、リプレイシステム |
| **UI開発** | UI Toolkit、uGUI、UMG（Unreal） |
| **パフォーマンス最適化** | Burstコンパイラ、Jobシステム、オブジェクトプーリング、プロファイリング |
| **ツール開発** | エディタ拡張、ビルド自動化、アセット管理 |

---

## 技術的な強みとAI活用への取り組み

私は「言語やツールの枠に縛られない開発能力」を重視しています。

- **AIとの共生**: C#以外（Rust, Python等）の言語については、AI（ChatGPT/GitHub Copilot）をペアプログラミングパートナーとして活用。設計ディスカッションやデバッグにAIを取り入れることで、「言語の壁を越え、必要なツールを自律的に作り上げる能力」を磨いています。

- **課題解決力**: 未知の技術スタックでも、仕様を素早く理解し、最短ルートで動作するプロトタイプを構築することが可能です。

---

## 主要プロジェクト

### CavalryFight（騎兵戦闘ゲーム）
**FPS × 騎乗アクション | Unity 6 | 開発中**

馬や動物に騎乗して弓矢で戦う、ユニークなマルチプレイヤーアクションゲーム。

**技術的特徴:**
- **MVVMアーキテクチャ** - ServiceLocatorパターンによる関心の分離
- **Unity Netcode** - ロビーシステム、ルーム管理、マッチメイキング対応
- **リプレイシステム** - カメラ操作付きのマッチ録画・再生機能
- **キャラクターカスタマイズ** - 50以上のオプション（P09 Modular Humanoid統合）
- **騎乗システム** - Malbers Horse AnimSet Proとの統合
- **UI Toolkit** - データバインディング対応のレスポンシブUI

**実装した主要システム:**
- `ICustomizationService` - キャラクター/馬の外見管理
- `IMatchService` - マッチライフサイクル、スコアリング、ゲームモード
- `IReplayService` - フレーム単位の状態記録と再生
- `ILobbyService` - AIオポネント対応マルチプレイヤーロビー（4段階の難易度）
- `IAudioService`, `IInputBindingService`, `IGameSettingsService`

**コードサンプル - MVVMパターン:**
```csharp
public class CustomizationViewModel : ViewModelBase
{
    private readonly ICustomizationService _service;

    public CharacterCustomization CurrentCharacter
    {
        get => _character;
        set => SetProperty(ref _character, value);
    }

    public event EventHandler? PreviewUpdated;

    private void ExecuteApply()
    {
        _service.SetCustomization(_workingCharacter, _workingMount);
        PreviewUpdated?.Invoke(this, EventArgs.Empty);
    }
}
```

---

### KingsLab（RandomTowerDefense）
**AI駆動タワーディフェンス | Unity 2020.3 DOTS | 完成**

ランダムなタワー配置、競合AIトレーニング、高度な技術システムを備えたローグライクタワーディフェンス。
学校の最終年度プロジェクトとして3ヶ月で制作。

**技術的特徴:**
- **Unity DOTS/ECS** - 高パフォーマンスなエンティティ管理のハイブリッドアーキテクチャ
- **ML-Agents強化学習** - デュアルエージェントシステム（ビルダーAI vs スポナーAI）
- **プロシージャルIK** - アニメーションクリップ不要のクリーチャー脚部アニメーション
- **GPU Boidsシミュレーション** - Compute Shaders使用
- **Burstコンパイラ + Jobシステム** - 数百エンティティで60+ FPS達成

**主要システム:**
- 空間分割によるマルチスレッドタワーターゲティング（クアドラントベース）
- Burstコンパイル済みの衝突検出とパスファインディング
- タワー合成システム（同タイプ3つ → 上位ランク）
- VFX Graphとゲームプレイシステムの統合

**パフォーマンス実績:**
- モバイルで200以上のアクティブエンティティを60+ FPSで処理
- オブジェクトプーリングによる効率的なメモリ管理
- マルチスレッドによる負荷分散

---

### LifeLikeSimulation（インタラクティブドラマ）
**インタラクティブドラマフレームワーク | Unity 6 | 完成**

実写動画を使用した分岐ストーリーゲームを作成するためのフレームワーク。

**技術的特徴:**
- **MVVM + Controller + ServiceLocator** アーキテクチャ
- **5言語ローカライズ対応**（日本語、英語、簡体字中国語、繁体字中国語、韓国語）
- **動画統合** - AssetBundle対応のシームレスな動画再生
- **信頼グラフシステム** - ストーリー結末に影響する動的なキャラクター関係
- **証拠システム** - 矛盾検出と証拠提示機能

**コアシステム:**
- `ICallFlowService` - 時限選択付きの対話フロー管理
- `IEvidenceService` - 証拠発見と矛盾チェック
- `ITrustGraphService` - 多次元の関係性追跡
- `ILocalizationService` / `IDialogueLocalizationService` - デュアルローカライズシステム

**ゲームコンセプト - "Operator: Night Signal":**
> プレイヤーは夜間緊急オペレーターとして10夜にわたる物語を体験。断片的で時に虚偽の通話から真実を見出す。選択による60以上のエンディングバリエーション。

---

### DevTools（開発ツール集）
**ゲーム開発支援ユーティリティ | Unity, UE5, デスクトップアプリ**

複数プラットフォームで再利用可能な開発支援ツールのコレクション。

**Unityエディタ拡張:**
| ツール名 | 説明 |
|----------|------|
| UnusedAssetDetector | 未使用アセットの検出と管理 |
| BuildSizeAnalyzer | JSONレポートによるビルドサイズ変化の追跡 |
| RuntimeAssetTracker | シーンスナップショットによるメモリリーク検出 |
| InputLatencyAnalyzer | 入力から画面表示までの遅延計測（ms/フレーム） |
| LogicPresentationSync | ロジックとVFX間のタイミングずれ検出 |

**UE5プラグイン:**
| ツール名 | 説明 |
|----------|------|
| UnifiedDebugPanel | Ability/Animation/AI状態のリアルタイム表示 |
| BlueprintComplexityAnalyzer | BP健全性スコアリングとC++移行提案 |
| AssetDependencyCostInspector | メモリ/ストリーミングコストの可視化 |
| GameplayLiveTuningDashboard | 履歴機能付きランタイムパラメータ調整 |

**スタンドアロンアプリケーション:**
| ツール名 | 技術スタック | 説明 |
|----------|--------------|------|
| GameDevScheduler | Tauri 2.0 (Rust + React) | ガントチャート式タスク管理 |
| TextToVideo | Python (Gradio) | AI動画生成（Replicate/ComfyUI対応） |
| RhythmNoteGenerator | Python (PySide6) | リズムゲーム用譜面自動生成 |

---

### AiAssistant（AIアシスタント）
**デスクトップAIアシスタント | WPF .NET 8 | 完成**

Microsoft Clippyにインスピレーションを受けた、現代的な機能を備えたフローティングデスクトップAIアシスタント。

**技術的特徴:**
- **マルチAIバックエンド** - Ollama、ChatGPT、Claude、LM Studioのスマートフォールバック対応
- **ストリーミングレスポンス** - リアルタイムトークン表示
- **Google統合** - カレンダー、Gmail、GitHub通知
- **生産性ツール** - ポモドーロ、デイリーゴール、クリップボード履歴
- **アニメーションキャラクター** - 6種類のSciFiペット、54個のGIFアニメーション

**アーキテクチャ:**
- 適切なasync/awaitとキャンセルサポートを備えたMVVMパターン
- サービスベース設計（`IAiService`, `ICalendarService`, `IGmailService`）
- 透明キャラクター背景のためのクロマキー処理

---

## その他のプロジェクト（UE5）

### The Last Witness（Commander）
**ヴィクトリア朝探偵ゲーム | Unreal Engine 5.7**

AIコンパニオンシステムを備えたナラティブ駆動型捜査ゲーム。
- イベント駆動型UIアーキテクチャ
- 性格特性を持つAIパートナー「ABEL」
- 証拠相関と推理メカニクス

### Soul Reaper（One-Night-One-Loop）
**トップダウンローグライト | Unreal Engine 5.7**

魂収集とウェーブベース戦闘のアクションローグライト。
- バフ/アビリティ管理のためのGameplay Ability System（GAS）
- 状態管理のためのGameplayTags
- サブシステムベースアーキテクチャ

---

## 技術的な設計思想

1. **クリーンアーキテクチャ** - MVVM/MVCパターン、インターフェースベースのサービス、依存性注入
2. **パフォーマンス優先** - 必要に応じたDOTS採用、プロファイリング駆動の最適化、オブジェクトプーリング
3. **保守性の高いコード** - 日本語ドキュメント、一貫した命名規則、モジュラー設計
4. **データ駆動設計** - ScriptableObjects、DataAssets、設定の分離

---

## 自己研鑽・今後の展望

- **継続的な学習**: 現在はAIの助けを借りて多言語実装を行っていますが、今後は各言語のコアライブラリや低レイヤーへの理解を深め、より精度の高い設計を目指します。
- **最新技術の追随**: Unity 6の最新機能や、大規模LLMのゲームエンジン統合に関心を持ち、検証を続けています。

---
