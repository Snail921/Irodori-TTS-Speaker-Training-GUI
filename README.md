# Irodori-TTS V5 Small Speaker Training GUI

Irodori-TTS V5 Small向けのSpeaker Inversion学習GUIです。既存のIrodori-TTS環境へ必要ファイルをコピーするだけで利用できます。GUI専用のPython環境は不要です。

## 導入と起動

1. Irodori-TTS V5 Smallの推論環境をセットアップします。新規に文字起こしをする場合はWhisperサーバーも起動します（既定: http://127.0.0.1:8000）。
2. このリポジトリをZIPでダウンロード・展開し、次の6ファイルを、`train.py` があるIrodori-TTSフォルダへドラッグ＆ドロップします。

```text
speaker_training_gui.py
speaker_training_job_runner.py
speaker_training_transcribe_client.py
speaker_training_test_worker.py
start_speaker_training_gui.bat
open_when_ready.ps1
```

3. `Irodori-TTS/speaker-training/<話者名>/audio/` に学習音声を配置します。
4. コピーした `start_speaker_training_gui.bat` をダブルクリックします。GUIの既定URLは http://127.0.0.1:7862 です。
5. 終了するには起動時に開いたCLIウィンドウでCtrl+Cを押してください。GUIが起動した学習・前処理ジョブとテスト用プロセスも停止します。ブラウザーを閉じるだけでは終了しません。

Irodori-TTS本体の `README.md`、`LICENSE`、`docs`、`tests` を置き換える必要はありません。上記6ファイルだけをコピーしてください。

```text
Irodori-TTS/
  .venv/
  train.py
  infer.py
  prepare_manifest.py
  configs/
  speaker_training_gui.py
  speaker_training_job_runner.py
  speaker_training_transcribe_client.py
  speaker_training_test_worker.py
  start_speaker_training_gui.bat
  open_when_ready.ps1
  speaker-training/<話者名>/audio/
  speaker-embeddings/<話者名>/<日時>/
```

## 既存のデータセットを使う

旧GUIの `speaker-training/<話者名>/` から `audio/`、`metadata.jsonl`、`review_state.json`（保存済みの場合）を、新しいGUIの同じ位置へコピーします。話者名と音声の相対配置を保ってください。レビュー画面で文字起こしと承認状態を確認し、「manifestを作成」から進めます。V5用に `train_manifest_v5.jsonl` と `latents_v5/` を作成します。承認済みデータの学習・試聴にはWhisper接続は不要です。

V5 Smallのモデルが空欄の場合は学習・試聴の両画面で同じベースモデルの `model.safetensors` を選びます。学習後は試聴タブの一覧を更新してチェックポイントを選択します。話し方欄はV5のstyle caption、読み上げ欄は範囲タグを含めたセリフです。採用した `.speaker.safetensors` をV5サーバーの `voices/<話者名>.speaker.safetensors` にコピーすると同じ話者を利用できます。

### 学習時のメモリ

このGUIの学習初期値はfp32、Batch Size 8、WindowsのDataLoader Workers 0です。同じGPUでMiRaiサーバーを起動中に、モデルを読み込む段階でWindowsエラー1455（ページングファイル不足）が出た場合は、MiRaiサーバーをCtrl+Cで終了してから学習を再実行してください。GUIで試聴が終わったらGUIを終了するか、試聴モデルを解放してからサーバーを起動できます。

## 操作

文字起こし → 音声付きレビュー・修正・承認 → manifest/latent生成 → 話者埋め込み学習 → チェックポイント比較。

学習とテストはIrodori-TTS本体のコードとuv環境を使用します。文字起こしはWhisper APIを利用します。


## マニュアル

- [日本語](docs/MANUAL_JA.md)
- [English](docs/MANUAL_EN.md)

## License

MIT。Irodori-TTS、Whisper、モデルのライセンスはそれぞれの配布元に従います。
