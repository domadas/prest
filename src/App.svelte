<script lang="ts">
  import { invoke } from "@tauri-apps/api/core";
  import { listen, type UnlistenFn } from "@tauri-apps/api/event";
  import { getCurrentWindow } from "@tauri-apps/api/window";
  import { onMount } from "svelte";
  import "$lib/assets/css/global.scss";
  import { appConfig, tauriCommands, tauriEvents } from "$lib/config/app";
  import { DownloadTracker } from "$lib/utils/download";
  import type { DownloadProgressEvent, ExtractProgressEvent } from "$lib/types/events";

  let error = "";
  let speedMb = "";
  let percentage = 0;
  let totalLabel = "";
  let phase = "Подготовка к запуску";
  let detail = "Проверяем компоненты лаунчера";
  let loading = false;
  const tracker = new DownloadTracker();
  const minimize = () => getCurrentWindow().minimize();
  const closeApplication = () => invoke(tauriCommands.closeApp);

  async function startDownload() {
    try {
      error = "";
      tracker.reset();
      await invoke<string>(tauriCommands.startDownload);
    } catch (cause) {
      error = String(cause);
      phase = "Не удалось запустить";
      detail = "Проверьте подключение и повторите запуск";
    }
  }

  onMount(() => {
    if (import.meta.env.DEV && !(window as any).__TAURI_INTERNALS__) {
      loading = true;
      phase = "Входим в шахту";
      detail = "Загружаем компоненты лаунчера";
      percentage = 68;
      return;
    }
    let timer: ReturnType<typeof setTimeout>;
    let disposed = false;
    const unlisteners: UnlistenFn[] = [];

    async function setup() {
      try {
        unlisteners.push(await listen<DownloadProgressEvent>(tauriEvents.downloadProgress, (event) => {
          loading = true;
          phase = "Загружаем Java";
          detail = "Подготавливаем среду для игры";
          const progress = tracker.update(event.payload.downloaded, event.payload.total);
          percentage = progress.percentage;
          speedMb = progress.speed;
          totalLabel = tracker.formatTotalLabel(event.payload.total);
        }));
        unlisteners.push(await listen<ExtractProgressEvent>(tauriEvents.extractProgress, (event) => {
          loading = true;
          phase = "Распаковываем Java";
          detail = "Осталось совсем немного";
          percentage = tracker.percentageCalculation(event.payload.processed, event.payload.total);
          speedMb = "";
          totalLabel = "";
        }));
        unlisteners.push(await listen<string>(tauriEvents.error, (event) => {
          error = event.payload;
          phase = "Ошибка запуска";
          detail = "Не удалось подготовить лаунчер";
          speedMb = "";
        }));
        unlisteners.push(await listen(tauriEvents.running, () => {
          phase = "Входим в шахту";
          detail = "Запускаем PrisonMine";
          loading = false;
        }));
        unlisteners.push(await listen(tauriEvents.done, () => {
          void closeApplication();
        }));
        if (disposed) {
          unlisteners.forEach((stop) => stop());
        } else {
          timer = setTimeout(() => { void startDownload(); }, appConfig.download.initialDelay);
        }
      } catch (cause) {
        error = String(cause);
        phase = "Ошибка запуска";
        detail = "Не удалось подготовить лаунчер";
      }
    }
    void setup();
    return () => {
      disposed = true;
      clearTimeout(timer);
      unlisteners.forEach((stop) => stop());
    };
  });
</script>

<svelte:head>
  <title>PrisonMine — запуск</title>
  <meta name="viewport" content="width=device-width, initial-scale=1" />
</svelte:head>

<div class="window">
  <header class="topbar" data-tauri-drag-region>
    <div class="brand" data-tauri-drag-region>
      <img src="/prisonmine-logo.svg" alt="" class="logo" draggable="false" />
      <span data-tauri-drag-region>PRISONMINE</span>
    </div>
    <div class="controls">
      <span class="edition" data-tauri-drag-region>LAUNCHER / 01</span>
      <button type="button" aria-label="Свернуть" onclick={minimize}>−</button>
      <button type="button" aria-label="Закрыть" onclick={closeApplication}>×</button>
    </div>
  </header>

  <main class="content" data-tauri-drag-region>
    <p class="eyebrow" data-tauri-drag-region>ПОДГОТОВКА К ЗАПУСКУ</p>
    <h1 data-tauri-drag-region>{phase}</h1>
    <p class="detail" data-tauri-drag-region>{detail}</p>

    <section class="progress" aria-label="Ход запуска">
      <div class="progress-label">
        <span>{error ? "Ошибка" : loading ? phase : "Запуск лаунчера"}</span>
        <span>{loading ? Math.round(percentage) + "%" : ""}</span>
      </div>
      <div class:failed={!!error} class="track" role="progressbar"
        aria-valuenow={Math.round(percentage)} aria-valuemin="0" aria-valuemax="100">
        <div class="fill" style:width={loading ? percentage + "%" : "16%"}></div>
      </div>
      {#if error}
        <p class="error" role="alert">{error}</p>
      {:else}
        <p class="meta">{loading && speedMb ? speedMb + " Mbps" : "PRISONMINE • ЗАПУСК"}{loading && totalLabel ? "  /  " + totalLabel : ""}</p>
      {/if}
    </section>
  </main>
</div>

<style>
  :global(html), :global(body) {
    background: transparent;
    width: 100%;
    height: 100%;
    overflow: hidden;
  }
  .window {
    width: 100vw;
    height: 100vh;
    overflow: hidden;
    background: #0b0d0c;
    border: 1px solid #3b403d;
    border-radius: 10px;
    color: #f5f7f3;
    font-family: "Open Sans", Arial, sans-serif;
    box-shadow: inset 0 0 0 1px #111613;
  }
  .topbar {
    display: flex;
    align-items: center;
    justify-content: space-between;
    padding: 21px 24px 0;
    height: 53px;
  }
  .brand { display: flex; align-items: center; gap: 10px; font-size: 15px; font-weight: 800; letter-spacing: .07em; }
  .logo { width: 28px; height: 28px; pointer-events: none; }
  .controls { display: flex; align-items: center; gap: 8px; }
  .edition { color: #919b92; font-size: 10px; letter-spacing: .13em; margin-right: 7px; }
  button { width: 24px; height: 24px; padding: 0; border: 0; color: #cbd1cb; background: transparent; font-size: 19px; line-height: 20px; cursor: pointer; }
  button:hover { color: #e8ff29; }
  .content { padding: 31px 25px 20px; }
  .eyebrow { color: #e8ff29; font-size: 10px; font-weight: 800; letter-spacing: .17em; }
  h1 { margin-top: 9px; font-size: 28px; font-weight: 800; line-height: 1.15; letter-spacing: -.025em; }
  .detail { margin-top: 5px; font-size: 12px; color: #9da69f; }
  .progress { margin-top: 34px; }
  .progress-label { display: flex; justify-content: space-between; font-size: 11px; font-weight: 650; margin-bottom: 8px; }
  .track { height: 5px; background: #2b302d; border-radius: 4px; overflow: hidden; }
  .fill { height: 100%; background: #e8ff29; border-radius: 4px; transition: width .25s ease; }
  .failed .fill { background: #ff6868; }
  .meta, .error { margin-top: 13px; font-size: 10px; letter-spacing: .07em; color: #879188; }
  .error { color: #ff8787; letter-spacing: 0; max-height: 27px; overflow: hidden; }
</style>
