name: Construire Aura
on:
  push:
    branches: [main]
  workflow_dispatch:
jobs:
  build:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-java@v4
        with:
          distribution: temurin
          java-version: '17'
      - uses: gradle/actions/setup-gradle@v4
        with:
          gradle-version: '8.7'
      - name: Cle de signature
        run: |
          base64 -d > aura.jks <<'AURA_B64'
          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
          AURA_B64
      - name: Ecrire le projet
        run: |
          set -e
          mkdir -p "$(dirname app/build.gradle)"
          cat > app/build.gradle <<'AURA_EOF'
          plugins {
              id 'com.android.application'
              id 'org.jetbrains.kotlin.android'
          }

          android {
              namespace 'com.aura.assistant'
              compileSdk 34

              defaultConfig {
                  applicationId 'com.aura.assistant'
                  minSdk 26
                  targetSdk 34
                  versionCode 2
                  versionName '2.0'
              }
              signingConfigs {
                  debug {
                      storeFile file("${rootDir}/aura.jks")
                      storePassword "aurapass"
                      keyAlias "aura"
                      keyPassword "aurapass"
                  }
              }
              compileOptions {
                  sourceCompatibility JavaVersion.VERSION_17
                  targetCompatibility JavaVersion.VERSION_17
              }
              kotlinOptions { jvmTarget = '17' }
          }

          dependencies {
              implementation 'com.alphacephei:vosk-android:0.3.47'
              implementation 'net.java.dev.jna:jna:5.13.0@aar'
          }
          AURA_EOF
          mkdir -p "$(dirname app/src/main/AndroidManifest.xml)"
          cat > app/src/main/AndroidManifest.xml <<'AURA_EOF'
          <?xml version="1.0" encoding="utf-8"?>
          <manifest xmlns:android="http://schemas.android.com/apk/res/android">

              <uses-permission android:name="android.permission.RECORD_AUDIO" />
              <uses-permission android:name="android.permission.INTERNET" />
              <uses-permission android:name="android.permission.FOREGROUND_SERVICE" />
              <uses-permission android:name="android.permission.FOREGROUND_SERVICE_MICROPHONE" />
              <uses-permission android:name="android.permission.POST_NOTIFICATIONS" />
              <uses-permission android:name="android.permission.VIBRATE" />

              <queries>
                  <intent>
                      <action android:name="android.intent.action.MAIN" />
                      <category android:name="android.intent.category.LAUNCHER" />
                  </intent>
                  <intent>
                      <action android:name="android.intent.action.TTS_SERVICE" />
                  </intent>
              </queries>

              <application
                  android:label="Aura"
                  android:theme="@android:style/Theme.DeviceDefault.Light">

                  <activity
                      android:name=".MainActivity"
                      android:exported="true">
                      <intent-filter>
                          <action android:name="android.intent.action.MAIN" />
                          <category android:name="android.intent.category.LAUNCHER" />
                      </intent-filter>
                  </activity>

                  <service
                      android:name=".ListenService"
                      android:exported="false"
                      android:foregroundServiceType="microphone" />

                  <service
                      android:name=".PhoneAccessibility"
                      android:exported="true"
                      android:permission="android.permission.BIND_ACCESSIBILITY_SERVICE">
                      <intent-filter>
                          <action android:name="android.accessibilityservice.AccessibilityService" />
                      </intent-filter>
                      <meta-data
                          android:name="android.accessibilityservice"
                          android:resource="@xml/accessibility_config" />
                  </service>
              </application>
          </manifest>
          AURA_EOF
          mkdir -p "$(dirname app/src/main/java/com/aura/assistant/Commands.kt)"
          cat > app/src/main/java/com/aura/assistant/Commands.kt <<'AURA_EOF'
          package com.aura.assistant

          import android.content.Context
          import android.content.Intent
          import android.hardware.camera2.CameraCharacteristics
          import android.hardware.camera2.CameraManager
          import android.media.AudioManager
          import android.os.Handler
          import android.os.Looper
          import java.text.Normalizer

          /** keep = rester réveillée ; say = ce qu'Aura répond à voix haute. */
          class Outcome(val keep: Boolean, val say: String?)

          class AppInfo(val label: String, val pkg: String)

          object Commands {
              private var torchOn = false

              private val FILLERS = setOf(
                  "l", "le", "la", "les", "un", "une", "application", "appli", "app",
                  "moi", "s", "il", "te", "plait", "stp"
              )

              fun normalize(s: String): String {
                  val d = Normalizer.normalize(s, Normalizer.Form.NFD)
                      .replace(Regex("\\p{InCombiningDiacriticalMarks}+"), "")
                  return d.lowercase()
                      .replace(Regex("[^a-z0-9 ]"), " ")
                      .replace(Regex("\\s+"), " ")
                      .trim()
              }

              fun lev(a: String, b: String): Int {
                  val dp = IntArray(b.length + 1) { it }
                  for (i in 1..a.length) {
                      var prev = dp[0]
                      dp[0] = i
                      for (j in 1..b.length) {
                          val tmp = dp[j]
                          dp[j] = minOf(dp[j] + 1, dp[j - 1] + 1, prev + if (a[i - 1] == b[j - 1]) 0 else 1)
                          prev = tmp
                      }
                  }
                  return dp[b.length]
              }

              /** Cherche la phrase secrète (même mal comprise). Renvoie ce qui suit, ou null si absente. */
              fun findWake(t: String, wake: String): String? {
                  val tokens = t.split(" ").filter { it.isNotEmpty() }
                  val n = wake.split(" ").filter { it.isNotEmpty() }.size
                  val tol = maxOf(1, wake.length / 5)
                  for (start in tokens.indices) {
                      for (len in maxOf(1, n - 1)..(n + 1)) {
                          if (start + len > tokens.size) continue
                          val win = tokens.subList(start, start + len).joinToString(" ")
                          if (lev(win, wake) <= tol) {
                              return tokens.drop(start + len).joinToString(" ")
                          }
                      }
                  }
                  return null
              }

              private fun matches(tokens: List<String>, c: String, k: String): Boolean {
                  if (k.contains(' ')) return c.contains(k)
                  val tol = if (k.length >= 8) 2 else if (k.length >= 5) 1 else 0
                  return tokens.any { t ->
                      t == k || (k.length >= 5 && t.startsWith(k)) || (tol > 0 && lev(t, k) <= tol)
                  }
              }

              fun run(ctx: Context, c: String): Outcome {
                  val acc = PhoneAccessibility.instance
                  val tokens = c.split(" ").filter { it.isNotEmpty() }
                  fun has(vararg k: String): Boolean = k.any { matches(tokens, c, it) }
                  fun gesture(msg: String, f: (PhoneAccessibility) -> Unit): Outcome {
                      if (acc == null) return Outcome(true, "L'accessibilité n'est pas activée")
                      f(acc)
                      return Outcome(true, msg)
                  }

                  val first = tokens.firstOrNull() ?: ""
                  val rest = tokens.drop(1).joinToString(" ")

                  return when {
                      first.startsWith("ouvr") || first in setOf("lance", "lances", "lancer", "demarre", "demarrer") ->
                          openApp(ctx, rest)
                      first.startsWith("ecri") ->
                          gesture("J'écris") { it.typeText(rest) }
                      has("stop", "tais toi", "silence", "merci", "dors") ->
                          Outcome(false, "D'accord, je me rendors")
                      has("aide") ->
                          Outcome(true, "Je sais ouvrir une application, descendre, monter, aller à gauche ou à droite, " +
                              "aimer, toucher, revenir en arrière, aller à l'accueil, changer le volume et allumer la lampe")
                      has("volume", "son") -> {
                          val am = ctx.getSystemService(AudioManager::class.java)
                          val lower = has("moins", "baisse", "bas", "diminue", "doucement")
                          val dir = if (lower) AudioManager.ADJUST_LOWER else AudioManager.ADJUST_RAISE
                          am.adjustStreamVolume(AudioManager.STREAM_MUSIC, dir, AudioManager.FLAG_SHOW_UI)
                          Outcome(true, if (lower) "Je baisse le volume" else "Je monte le volume")
                      }
                      has("lampe", "torche", "lumiere") -> Outcome(true, toggleTorch(ctx))
                      has("retour", "arriere") -> gesture("Retour") { it.back() }
                      has("accueil", "maison") -> gesture("Accueil") { it.home() }
                      has("recent") -> gesture("Applications récentes") { it.recents() }
                      has("notification") -> gesture("Notifications") { it.notifications() }
                      has("reglage rapide", "reglages rapides") -> gesture("Réglages rapides") { it.quickSettings() }
                      has("verrouille", "bloque") -> gesture("Je verrouille") { it.lock() }
                      has("capture", "screenshot") -> gesture("Capture d'écran") { it.screenshot() }
                      has("j aime", "like", "double") -> gesture("J'aime") { it.tapCenter(2) }
                      has("touche", "clique", "appuie") -> gesture("Je touche") { it.tapCenter(1) }
                      has("gauche") -> gesture("À gauche") { it.swipeLeft() }
                      has("droite") -> gesture("À droite") { it.swipeRight() }
                      has("remonte", "monte", "precedent", "precedente", "haut", "recule") ->
                          gesture("Je monte") { it.scrollUp() }
                      has("scrol", "skrol", "ecroul", "descend", "defile", "suivant", "suivante", "suite", "bas", "avance") ->
                          gesture("Je descends") { it.scrollDown() }
                      else -> Outcome(true, "Je n'ai pas compris : $c")
                  }
              }

              private fun toggleTorch(ctx: Context): String {
                  return try {
                      val cm = ctx.getSystemService(CameraManager::class.java)
                      val id = cm.cameraIdList.firstOrNull {
                          cm.getCameraCharacteristics(it).get(CameraCharacteristics.FLASH_INFO_AVAILABLE) == true
                      } ?: return "Je n'ai pas de lampe"
                      torchOn = !torchOn
                      cm.setTorchMode(id, torchOn)
                      if (torchOn) "Lampe allumée" else "Lampe éteinte"
                  } catch (e: Exception) {
                      "Je n'arrive pas à utiliser la lampe"
                  }
              }

              private fun findApp(ctx: Context, spoken: String): AppInfo? {
                  val key = spoken.replace(" ", "")
                  val pm = ctx.packageManager
                  val q = Intent(Intent.ACTION_MAIN).addCategory(Intent.CATEGORY_LAUNCHER)
                  var best: AppInfo? = null
                  var bestScore = Int.MAX_VALUE
                  for (ri in pm.queryIntentActivities(q, 0)) {
                      val label = ri.loadLabel(pm).toString()
                      val lab = normalize(label).replace(" ", "")
                      if (lab.isEmpty()) continue
                      val d = lev(lab, key)
                      val score = when {
                          lab == key -> 0
                          lab.startsWith(key) -> 1
                          lab.contains(key) -> 2
                          key.length >= 4 && lab.length >= 4 && key.contains(lab) -> 3
                          d <= maxOf(2, key.length / 3) -> 10 + d
                          else -> continue
                      }
                      if (score < bestScore) {
                          bestScore = score
                          best = AppInfo(label, ri.activityInfo.packageName)
                      }
                  }
                  return best
              }

              private fun openApp(ctx: Context, spoken: String): Outcome {
                  val name = spoken.split(" ").filter { it.isNotEmpty() && it !in FILLERS }.joinToString(" ")
                  if (name.replace(" ", "").length < 3) return Outcome(true, "Quelle application ?")
                  val app = findApp(ctx, name) ?: return Outcome(true, "Je ne trouve pas l'application $name")
                  val launch = ctx.packageManager.getLaunchIntentForPackage(app.pkg)
                      ?: return Outcome(true, "Je ne peux pas ouvrir " + app.label)
                  launch.addFlags(Intent.FLAG_ACTIVITY_NEW_TASK)

                  val acc = PhoneAccessibility.instance
                  val before = acc?.currentPackage()
                  val c2: Context = acc ?: ctx
                  try {
                      c2.startActivity(launch)
                  } catch (e: Exception) {
                  }
                  if (acc != null) {
                      Handler(Looper.getMainLooper()).postDelayed({
                          val now = acc.currentPackage()
                          if (now != app.pkg && now == before) {
                              acc.openViaLauncher(app.label) {
                                  Speaker.say("Je n'arrive pas à ouvrir " + app.label)
                              }
                          }
                      }, 1800)
                  }
                  return Outcome(true, "J'ouvre " + app.label)
              }
          }
          AURA_EOF
          mkdir -p "$(dirname app/src/main/java/com/aura/assistant/ListenService.kt)"
          cat > app/src/main/java/com/aura/assistant/ListenService.kt <<'AURA_EOF'
          package com.aura.assistant

          import android.app.Notification
          import android.app.NotificationChannel
          import android.app.NotificationManager
          import android.app.Service
          import android.content.Context
          import android.content.Intent
          import android.content.pm.ServiceInfo
          import android.os.Build
          import android.os.IBinder
          import android.os.SystemClock
          import android.os.VibrationEffect
          import android.os.Vibrator
          import android.util.Log
          import org.json.JSONObject
          import org.vosk.Model
          import org.vosk.Recognizer
          import org.vosk.android.RecognitionListener
          import org.vosk.android.SpeechService
          import java.io.File

          class ListenService : Service(), RecognitionListener {

              companion object {
                  @Volatile
                  var running = false

                  @Volatile
                  var activeUntil = 0L

                  @Volatile
                  var lastHeard = ""
              }

              private var model: Model? = null
              private var speech: SpeechService? = null

              override fun onBind(intent: Intent?): IBinder? = null

              private fun notif(text: String): Notification =
                  Notification.Builder(this, "aura")
                      .setContentTitle("Aura est à l'écoute")
                      .setContentText(text)
                      .setSmallIcon(android.R.drawable.ic_btn_speak_now)
                      .build()

              override fun onStartCommand(intent: Intent?, flags: Int, startId: Int): Int {
                  if (intent?.action == "STOP") {
                      stopSelf()
                      return START_NOT_STICKY
                  }
                  if (running) return START_STICKY

                  val ch = NotificationChannel("aura", "Aura", NotificationManager.IMPORTANCE_LOW)
                  getSystemService(NotificationManager::class.java).createNotificationChannel(ch)
                  val n = notif("Dis ta phrase secrète pour me réveiller")
                  if (Build.VERSION.SDK_INT >= 29) {
                      startForeground(1, n, ServiceInfo.FOREGROUND_SERVICE_TYPE_MICROPHONE)
                  } else {
                      startForeground(1, n)
                  }
                  running = true
                  lastHeard = ""

                  Speaker.init(this)
                  Speaker.onSpeaking = { speaking -> speech?.setPause(speaking) }

                  Thread {
                      try {
                          val m = Model(File(filesDir, "model").absolutePath)
                          model = m
                          val rec = Recognizer(m, 16000f)
                          val s = SpeechService(rec, 16000f)
                          speech = s
                          s.startListening(this)
                          Speaker.say("Aura est prête")
                      } catch (e: Exception) {
                          Log.e("Aura", "Erreur démarrage", e)
                          Speaker.say("Erreur au démarrage")
                      }
                  }.start()
                  return START_STICKY
              }

              override fun onDestroy() {
                  running = false
                  activeUntil = 0L
                  Speaker.onSpeaking = null
                  try {
                      speech?.stop()
                      speech?.shutdown()
                      model?.close()
                  } catch (e: Exception) {
                  }
                  Speaker.shutdown()
                  super.onDestroy()
              }

              private fun vibrate() {
                  val v = getSystemService(Vibrator::class.java)
                  v.vibrate(VibrationEffect.createOneShot(80, VibrationEffect.DEFAULT_AMPLITUDE))
              }

              private fun finish(o: Outcome, now: Long) {
                  activeUntil = if (o.keep) now + 15000 else 0
                  Speaker.say(o.say)
              }

              private fun handle(raw: String) {
                  val t = Commands.normalize(raw)
                  if (t.isEmpty()) return
                  lastHeard = raw
                  getSystemService(NotificationManager::class.java).notify(1, notif("Entendu : $raw"))

                  val saved = getSharedPreferences("aura", Context.MODE_PRIVATE)
                      .getString("wake", "reveille toi") ?: "reveille toi"
                  val wake = Commands.normalize(saved)
                  val now = SystemClock.elapsedRealtime()
                  val rest = if (wake.isNotEmpty()) Commands.findWake(t, wake) else null

                  if (rest != null) {
                      vibrate()
                      if (rest.isEmpty()) {
                          activeUntil = now + 15000
                          Speaker.say("Je t'écoute")
                      } else {
                          finish(Commands.run(this, rest), now)
                      }
                  } else if (now < activeUntil) {
                      finish(Commands.run(this, t), now)
                  }
              }

              override fun onResult(hypothesis: String?) {
                  if (hypothesis == null) return
                  handle(JSONObject(hypothesis).optString("text"))
              }

              override fun onPartialResult(hypothesis: String?) {}
              override fun onFinalResult(hypothesis: String?) {}
              override fun onError(exception: Exception?) {
                  Log.e("Aura", "Erreur reconnaissance", exception)
              }
              override fun onTimeout() {}
          }
          AURA_EOF
          mkdir -p "$(dirname app/src/main/java/com/aura/assistant/MainActivity.kt)"
          cat > app/src/main/java/com/aura/assistant/MainActivity.kt <<'AURA_EOF'
          package com.aura.assistant

          import android.Manifest
          import android.app.Activity
          import android.content.Context
          import android.content.Intent
          import android.content.pm.PackageManager
          import android.os.Bundle
          import android.provider.Settings
          import android.widget.Button
          import android.widget.EditText
          import android.widget.LinearLayout
          import android.widget.ScrollView
          import android.widget.TextView
          import android.widget.Toast

          class MainActivity : Activity() {
              private lateinit var status: TextView
              private lateinit var info: TextView

              private val ticker = object : Runnable {
                  override fun run() {
                      refresh()
                      status.postDelayed(this, 1000)
                  }
              }

              private fun micOk(): Boolean =
                  checkSelfPermission(Manifest.permission.RECORD_AUDIO) == PackageManager.PERMISSION_GRANTED

              private fun ok(b: Boolean): String = if (b) "✅" else "❌"

              private fun refresh() {
                  status.text = ok(micOk()) + " Micro\n" +
                      ok(ModelStore.isReady(this)) + " Modèle de voix\n" +
                      ok(PhoneAccessibility.instance != null) + " Accessibilité\n" +
                      ok(ListenService.running) + " Écoute active\n\n" +
                      "Dernière phrase entendue :\n« " + ListenService.lastHeard + " »"
              }

              override fun onCreate(savedInstanceState: Bundle?) {
                  super.onCreate(savedInstanceState)
                  val prefs = getSharedPreferences("aura", Context.MODE_PRIVATE)
                  val pad = (16 * resources.displayMetrics.density).toInt()
                  val root = LinearLayout(this)
                  root.orientation = LinearLayout.VERTICAL
                  root.setPadding(pad, pad, pad, pad)

                  fun addButton(label: String, action: () -> Unit) {
                      val b = Button(this)
                      b.text = label
                      b.setOnClickListener { action() }
                      root.addView(b)
                  }

                  val title = TextView(this)
                  title.text = "Aura – ton assistant vocal"
                  title.textSize = 22f
                  root.addView(title)

                  status = TextView(this)
                  status.setPadding(0, pad, 0, pad)
                  root.addView(status)

                  info = TextView(this)
                  root.addView(info)

                  addButton("1. Autoriser le micro") {
                      requestPermissions(arrayOf(Manifest.permission.RECORD_AUDIO, "android.permission.POST_NOTIFICATIONS"), 1)
                  }

                  val label = TextView(this)
                  label.text = "2. Ta phrase secrète de réveil (2 ou 3 mots français courants) :"
                  root.addView(label)
                  val phrase = EditText(this)
                  phrase.setSingleLine()
                  phrase.setText(prefs.getString("wake", "réveille toi"))
                  root.addView(phrase)
                  addButton("Enregistrer la phrase") {
                      prefs.edit().putString("wake", phrase.text.toString()).apply()
                      Toast.makeText(this, "Phrase enregistrée", Toast.LENGTH_SHORT).show()
                  }

                  addButton("3. Télécharger le modèle de voix (≈ 40 Mo)") {
                      info.text = "Téléchargement…"
                      Thread {
                          ModelStore.download(applicationContext) { msg -> runOnUiThread { info.text = msg } }
                          runOnUiThread { refresh() }
                      }.start()
                  }

                  addButton("4. Activer l'accessibilité") {
                      startActivity(Intent(Settings.ACTION_ACCESSIBILITY_SETTINGS))
                  }

                  addButton("5. Démarrer / arrêter l'écoute") {
                      if (ListenService.running) {
                          startService(Intent(this, ListenService::class.java).setAction("STOP"))
                      } else if (!micOk() || !ModelStore.isReady(this)) {
                          info.text = "Il manque le micro ou le modèle de voix."
                      } else {
                          startForegroundService(Intent(this, ListenService::class.java))
                      }
                  }

                  val testLabel = TextView(this)
                  testLabel.setPadding(0, pad, 0, 0)
                  testLabel.text = "Tester un ordre sans la voix (exécuté 4 secondes après, le temps d'aller sur l'écran voulu) :"
                  root.addView(testLabel)
                  val test = EditText(this)
                  test.setSingleLine()
                  test.hint = "ex : ouvre youtube"
                  root.addView(test)
                  addButton("Tester l'ordre") {
                      val order = Commands.normalize(test.text.toString())
                      Speaker.init(applicationContext)
                      info.text = "Exécution dans 4 secondes…"
                      status.postDelayed({
                          val o = Commands.run(applicationContext, order)
                          Speaker.say(o.say)
                          info.text = "Résultat : " + (o.say ?: "rien")
                      }, 4000)
                  }

                  val tip = TextView(this)
                  tip.setPadding(0, pad, 0, 0)
                  tip.text = "Astuce : si l'accessibilité est grisée, va dans Réglages > Applications > Aura, " +
                      "touche ⋮ en haut à droite puis « Autoriser les paramètres restreints ». " +
                      "Mets aussi la batterie d'Aura sur « Non restreint »."
                  root.addView(tip)

                  val scroll = ScrollView(this)
                  scroll.addView(root)
                  setContentView(scroll)
              }

              override fun onResume() {
                  super.onResume()
                  status.post(ticker)
              }

              override fun onPause() {
                  super.onPause()
                  status.removeCallbacks(ticker)
              }

              override fun onRequestPermissionsResult(requestCode: Int, permissions: Array<out String>, grantResults: IntArray) {
                  super.onRequestPermissionsResult(requestCode, permissions, grantResults)
                  refresh()
              }
          }
          AURA_EOF
          mkdir -p "$(dirname app/src/main/java/com/aura/assistant/ModelStore.kt)"
          cat > app/src/main/java/com/aura/assistant/ModelStore.kt <<'AURA_EOF'
          package com.aura.assistant

          import android.content.Context
          import java.io.BufferedInputStream
          import java.io.File
          import java.io.FileOutputStream
          import java.io.IOException
          import java.net.HttpURLConnection
          import java.net.URL
          import java.util.zip.ZipInputStream

          object ModelStore {
              private const val MODEL_URL = "https://alphacephei.com/vosk/models/vosk-model-small-fr-0.22.zip"

              fun isReady(ctx: Context): Boolean = File(ctx.filesDir, "model/am").exists()

              fun download(ctx: Context, progress: (String) -> Unit): Boolean {
                  return try {
                      val tmp = File(ctx.filesDir, "model_tmp")
                      tmp.deleteRecursively()
                      tmp.mkdirs()
                      val conn = URL(MODEL_URL).openConnection() as HttpURLConnection
                      conn.connectTimeout = 15000
                      conn.readTimeout = 30000
                      var bytes = 0L
                      ZipInputStream(BufferedInputStream(conn.inputStream)).use { zin ->
                          var e = zin.nextEntry
                          while (e != null) {
                              val rel = e.name.substringAfter('/')
                              if (rel.isNotEmpty()) {
                                  val out = File(tmp, rel)
                                  if (!out.canonicalPath.startsWith(tmp.canonicalPath)) throw IOException("zip invalide")
                                  if (e.isDirectory) {
                                      out.mkdirs()
                                  } else {
                                      out.parentFile?.mkdirs()
                                      FileOutputStream(out).use { fos -> bytes += zin.copyTo(fos) }
                                      progress("Téléchargement… " + (bytes / 1_000_000) + " Mo")
                                  }
                              }
                              e = zin.nextEntry
                          }
                      }
                      val dest = File(ctx.filesDir, "model")
                      dest.deleteRecursively()
                      tmp.renameTo(dest)
                      progress("Modèle de voix prêt ✅")
                      true
                  } catch (ex: Exception) {
                      progress("Erreur : " + ex.message)
                      false
                  }
              }
          }
          AURA_EOF
          mkdir -p "$(dirname app/src/main/java/com/aura/assistant/PhoneAccessibility.kt)"
          cat > app/src/main/java/com/aura/assistant/PhoneAccessibility.kt <<'AURA_EOF'
          package com.aura.assistant

          import android.accessibilityservice.AccessibilityService
          import android.accessibilityservice.GestureDescription
          import android.content.Intent
          import android.graphics.Path
          import android.os.Build
          import android.os.Bundle
          import android.os.Handler
          import android.os.Looper
          import android.view.accessibility.AccessibilityEvent
          import android.view.accessibility.AccessibilityNodeInfo

          class PhoneAccessibility : AccessibilityService() {

              companion object {
                  @Volatile
                  var instance: PhoneAccessibility? = null
              }

              override fun onServiceConnected() {
                  super.onServiceConnected()
                  instance = this
              }

              override fun onUnbind(intent: Intent?): Boolean {
                  instance = null
                  return super.onUnbind(intent)
              }

              override fun onDestroy() {
                  instance = null
                  super.onDestroy()
              }

              override fun onAccessibilityEvent(event: AccessibilityEvent?) {}
              override fun onInterrupt() {}

              private val w: Float get() = resources.displayMetrics.widthPixels.toFloat()
              private val h: Float get() = resources.displayMetrics.heightPixels.toFloat()

              private fun swipe(x1: Float, y1: Float, x2: Float, y2: Float, ms: Long = 250) {
                  val p = Path()
                  p.moveTo(x1, y1)
                  p.lineTo(x2, y2)
                  val g = GestureDescription.Builder()
                      .addStroke(GestureDescription.StrokeDescription(p, 0, ms))
                      .build()
                  dispatchGesture(g, null, null)
              }

              fun scrollDown() = swipe(w * 0.5f, h * 0.78f, w * 0.5f, h * 0.22f)
              fun scrollUp() = swipe(w * 0.5f, h * 0.22f, w * 0.5f, h * 0.78f)
              fun swipeLeft() = swipe(w * 0.85f, h * 0.5f, w * 0.15f, h * 0.5f)
              fun swipeRight() = swipe(w * 0.15f, h * 0.5f, w * 0.85f, h * 0.5f)

              fun tapCenter(times: Int = 1) {
                  val p = Path()
                  p.moveTo(w / 2, h / 2)
                  val b = GestureDescription.Builder()
                  for (i in 0 until times) {
                      b.addStroke(GestureDescription.StrokeDescription(p, i * 150L, 50))
                  }
                  dispatchGesture(b.build(), null, null)
              }

              fun back() { performGlobalAction(GLOBAL_ACTION_BACK) }
              fun home() { performGlobalAction(GLOBAL_ACTION_HOME) }
              fun recents() { performGlobalAction(GLOBAL_ACTION_RECENTS) }
              fun notifications() { performGlobalAction(GLOBAL_ACTION_NOTIFICATIONS) }
              fun quickSettings() { performGlobalAction(GLOBAL_ACTION_QUICK_SETTINGS) }

              fun lock() {
                  if (Build.VERSION.SDK_INT >= 28) performGlobalAction(GLOBAL_ACTION_LOCK_SCREEN)
              }

              fun screenshot() {
                  if (Build.VERSION.SDK_INT >= 28) performGlobalAction(GLOBAL_ACTION_TAKE_SCREENSHOT)
              }

              fun currentPackage(): String? = rootInActiveWindow?.packageName?.toString()

              fun typeText(t: String) {
                  val node = findFocus(AccessibilityNodeInfo.FOCUS_INPUT) ?: return
                  val old = node.text?.toString() ?: ""
                  val args = Bundle()
                  args.putCharSequence(AccessibilityNodeInfo.ACTION_ARGUMENT_SET_TEXT_CHARSEQUENCE, old + t)
                  node.performAction(AccessibilityNodeInfo.ACTION_SET_TEXT, args)
              }

              /** Plan B pour ouvrir une appli : accueil, tiroir d'applis, puis clic sur son nom. */
              fun openViaLauncher(label: String, onFail: () -> Unit) {
                  val hd = Handler(Looper.getMainLooper())
                  home()
                  hd.postDelayed({ swipe(w * 0.5f, h * 0.88f, w * 0.5f, h * 0.25f, 250) }, 900)
                  hd.postDelayed({
                      var done = false
                      val nodes = rootInActiveWindow?.findAccessibilityNodeInfosByText(label)
                      if (nodes != null) {
                          for (n in nodes) {
                              var cur: AccessibilityNodeInfo? = n
                              while (cur != null && !cur.isClickable) cur = cur.parent
                              if (cur != null && cur.performAction(AccessibilityNodeInfo.ACTION_CLICK)) {
                                  done = true
                                  break
                              }
                          }
                      }
                      if (!done) onFail()
                  }, 2200)
              }
          }
          AURA_EOF
          mkdir -p "$(dirname app/src/main/java/com/aura/assistant/Speaker.kt)"
          cat > app/src/main/java/com/aura/assistant/Speaker.kt <<'AURA_EOF'
          package com.aura.assistant

          import android.content.Context
          import android.os.Handler
          import android.os.Looper
          import android.speech.tts.TextToSpeech
          import android.speech.tts.UtteranceProgressListener
          import java.util.Locale

          object Speaker {
              private var tts: TextToSpeech? = null
              private var ready = false
              private var pending = 0
              private var queued: String? = null
              private val main = Handler(Looper.getMainLooper())

              /** Appelé avec true quand Aura parle (on coupe le micro), false quand elle a fini. */
              @Volatile
              var onSpeaking: ((Boolean) -> Unit)? = null

              fun init(ctx: Context) {
                  if (tts != null) return
                  tts = TextToSpeech(ctx.applicationContext) { status ->
                      main.post {
                          if (status == TextToSpeech.SUCCESS) {
                              tts?.language = Locale.FRENCH
                              tts?.setOnUtteranceProgressListener(object : UtteranceProgressListener() {
                                  override fun onStart(utteranceId: String?) {}
                                  override fun onDone(utteranceId: String?) { finished() }
                                  override fun onError(utteranceId: String?) { finished() }
                                  override fun onStop(utteranceId: String?, interrupted: Boolean) { finished() }
                              })
                              ready = true
                              val q = queued
                              queued = null
                              if (q != null) say(q)
                          }
                      }
                  }
              }

              private fun finished() {
                  main.post {
                      pending = maxOf(0, pending - 1)
                      main.postDelayed({
                          if (pending == 0) onSpeaking?.invoke(false)
                      }, 400)
                  }
              }

              fun say(text: String?) {
                  if (text.isNullOrEmpty()) return
                  main.post {
                      val t = tts
                      if (t == null || !ready) {
                          queued = text
                          return@post
                      }
                      pending++
                      onSpeaking?.invoke(true)
                      val r = t.speak(text, TextToSpeech.QUEUE_ADD, null, "aura" + System.nanoTime())
                      if (r != TextToSpeech.SUCCESS) {
                          pending = maxOf(0, pending - 1)
                          if (pending == 0) onSpeaking?.invoke(false)
                      }
                  }
              }

              fun shutdown() {
                  main.post {
                      tts?.stop()
                      tts?.shutdown()
                      tts = null
                      ready = false
                      pending = 0
                  }
              }
          }
          AURA_EOF
          mkdir -p "$(dirname app/src/main/res/values/strings.xml)"
          cat > app/src/main/res/values/strings.xml <<'AURA_EOF'
          <resources>
              <string name="acc_desc">Permet à Aura de toucher, faire défiler et ouvrir des applis quand tu le lui demandes.</string>
          </resources>
          AURA_EOF
          mkdir -p "$(dirname app/src/main/res/xml/accessibility_config.xml)"
          cat > app/src/main/res/xml/accessibility_config.xml <<'AURA_EOF'
          <?xml version="1.0" encoding="utf-8"?>
          <accessibility-service xmlns:android="http://schemas.android.com/apk/res/android"
              android:accessibilityEventTypes="typeAllMask"
              android:accessibilityFeedbackType="feedbackGeneric"
              android:accessibilityFlags="flagDefault"
              android:canPerformGestures="true"
              android:canRetrieveWindowContent="true"
              android:notificationTimeout="100"
              android:description="@string/acc_desc" />
          AURA_EOF
          mkdir -p "$(dirname build.gradle)"
          cat > build.gradle <<'AURA_EOF'
          plugins {
              id 'com.android.application' version '8.5.2' apply false
              id 'org.jetbrains.kotlin.android' version '1.9.24' apply false
          }
          AURA_EOF
          mkdir -p "$(dirname gradle.properties)"
          cat > gradle.properties <<'AURA_EOF'
          org.gradle.jvmargs=-Xmx2g
          kotlin.code.style=official
          AURA_EOF
          mkdir -p "$(dirname settings.gradle)"
          cat > settings.gradle <<'AURA_EOF'
          pluginManagement {
              repositories { google(); mavenCentral(); gradlePluginPortal() }
          }
          dependencyResolutionManagement {
              repositoriesMode.set(RepositoriesMode.FAIL_ON_PROJECT_REPOS)
              repositories { google(); mavenCentral() }
          }
          rootProject.name = "AuraAssistant"
          include ':app'
          AURA_EOF
      - name: Compiler
        run: gradle assembleDebug --no-daemon
      - uses: actions/upload-artifact@v4
        with:
          name: aura-apk
          path: app/build/outputs/apk/debug/app-debug.apk
