#Android Beacon Library 2.7 API

##AndroidModel

Rappresenta uno specifico modello di dispositivo Android basato sulle informazioni di build disponibili sul dispositivo.

###Costruttore

    AndroidModel(String version, String buildNumber, String model, String manufacturer)

###Metodi

    int matchScore(AndroidModel otherModel)

Calcola un confronto qualitativo tra 2 dispositivi Android differenti per capire quanto sono simili le risposte di livello di segnale del Bluetooth

##BackgroundPowerSaver

Creando un'istanza di questa classe e mantenendo un riferimento nella tua Application migliora la durata della batteria del 60% rallentando lo scan quando l'app è in background

##Beacon

Rappresenta un singolo Beacon (inteso come hardware) rilevato da un dispositivo Android.

> A Beacon is identified by a unique multi-part identifier, with the first of the ordered identifiers being more significant for the purposes of grouping beacons. A Beacon sends a Bluetooth Low Energy (BLE) advertisement that contains these three identifiers, along with the calibrated tx power (in RSSI) of the Beacon's Bluetooth transmitter. This class may only be instantiated from a BLE packet, and an RSSI measurement for the packet.  The class parses out the identifier, along with the calibrated tx power.  It then uses the measured RSSI and calibrated tx power to do a rough distance measurement (the mDistance field).

###Classi interne
Beacon.Builder, classe builder per oggetti di tipo Beacon

###Campi dati

    protected static BeaconDataFactory beaconDataFactory

Utilizzato per allegare dati ad un determinato Beacon, sia localmente che nel cloud

    protected static DistanceCalculator sDistanceCalculator

Interfaccia utilizzata per calcolare una distanza approssimativa dal beacon al dispositivo

##BeaconConsumer

Un'interfaccia per una Activity o un Service che vuole interagire con i beacon. L'interfaccia viene utilizzata insieme a BeaconManager e fornice una callback quando BeaconService è pronto per essere utilizzato. Finché questa callback non viene effettuata, collocare e monitorare beacons non è possibile. Nell'esempio, una Activity implementa BeaconConsumer, la lega (fa il bind) al suo servizio, poi quando riceve la callback che conferma che il servizio è pronto, inizia a monitorare.

    public class RangingActivity extends Activity implements BeaconConsumer {
      protected static final String TAG = "RangingActivity";
      private BeaconManager beaconManager = BeaconManager.getInstanceForApplication(this);
      @Override
      protected void onCreate(Bundle savedInstanceState) {
          super.onCreate(savedInstanceState);
          setContentView(R.layout.activity_ranging);
          beaconManager.bind(this);
      }

      @Override
      protected void onDestroy() {
          super.onDestroy();
          beaconManager.unbind(this);
      }

      @Override
      public void onBeaconServiceConnect() {
          beaconManager.setRangeNotifier(new RangeNotifier() {
            @Override
            public void didRangeBeaconsInRegion(Collection beacons, Region region) {
                 if (beacons.size() > 0) {
                      Log.i(TAG, "The first beacon I see is about "+beacons.iterator().next().getDistance()+" meters away.");
                 }
            }
          });

          try {
              beaconManager.startRangingBeaconsInRegion(new Region("myRangingUniqueId", null, null, null));
          } catch (RemoteException e) {
              e.printStackTrace();
          }
      }
  }
##BeaconData

Interfaccia, rappresenta dati lato server associati ad un beacon. Richiedere la registrazione di un servizio web per raggiungere i dati.

##BeaconDataNotifier
Interfaccia, notifica quando un dato lato server di un beacon è disponibile presso un servizio web.

##BeaconDataFactory

Interfaccia, può essere configurata per l'archivio dati (?) pubblico del beacon, o privato. In quello pubblico, puoi leggere qualsiasi valore ma scrivere solo i valori dei beacons che hai creato.

###Metodi
    void requestBeaconData(Beacon beacon, BeaconDataNotifier notifier)
Chiamata asincrona quando il dato è disponibile, viene passato all'interfaccia BeaconDataNotifier.

##BeaconManager

Classe utilizzata per impostare le interazioni con un beacon da Activity o Service. Utilizzata assieme all'interfaccia BeaconConsumer, che fornire una callback quando BeaconService è pronta per essere utilizzata.

###Campi dati

    protected static BeaconManager client
niente documentazione

    protected RangeNotifier rangeNotifier
niente documentazione

    protected RangeNotifier dataRequestNotifier
niente documentazione

    protected MonitorNotifier monitorNotifier
niente documentazione

    public static final long DEFAULT_FOREGROUND_SCAN_PERIOD
La durata di default (in millisecondi) del ciclo di scan del bluetooth

    public static final long DEFAULT_FOREGROUND_BETWEEN_SCAN_PERIOD
La durata di default (in ms) spesa senza scannerizzare tra ogni ciclo di scan del bluetooth

    DEFAULT_BACKGROUND_SCAN_PERIOD
La durata di default del ciclo di scan del bluetooth quando nessun client di scan/monitoraggio è in primo piano

    DEFAULT_BACKGROUND_BETWEEN_SCAN_PERIOD
La durata di default (in ms) spesa senza fare lo scan tra ogni ciclo di scan del bluetooth quando nessun client di monitoraggio è in primo piano

    public static final long DEFAULT_EXIT_PERIOD
La durata di default del tempo di uscita dalla regione

###Metodi

    public boolean checkAvailability() throws BleNotAvailableException
Controlla se BLE è supportato dal dispositivo Android e si assicura che sia attivato

    public void bind(BeaconConsumer consumer)
Lega un Activity o un Service ad un BeaconService. L'Activity/Service deve implementare l'interfaccia beaconConsumer in modo che possa ricevere la callback quando il servizio è pronto per essere usato

    altri metodi
http://altbeacon.github.io/android-beacon-library/javadoc/org/altbeacon/beacon/BeaconManager.html#client

##BeaconParser

Un BeaconParser può essere utilizzato per dire alla libreria come decifrare i campi di un annuncio pubblicitario (advertisement?) BLE, specificando che offset di byte coincide con quali campi.

##BeaconService

Nessuna documentazione, estende la classe Service (componente di un'applicazione che rappresenta sia il desiderio di un'applicazione di eseguire una operazione a lungo tempo di esecuzione mentre non si interagisce con l'utente o non si forniscono funzionalità da usare per altre applicazioni. Ogni service deve avere un corrispondente dichiarazione di <service> nel suo pacchetto AndroidManifest.xml).

###Metodi

    public IBinder onBind(Intent intent)
Quando si lega ad un servizio, ritorna un'interfaccia al nostro messaggero per inviare messaggi al service.

    public void onCreate()
no documentazione

    public void onDestroy()
no documentazione

    public void startRangingBeaconsInRegion(Region region, Callback callback)
no documentazione

##BeaconSimlulator

Interfaccia, no documentazione.

###Metodi

    List<Beacon> getBeacons()

No documentazione

##BeaconTrasmitter

Fornisce un meccanismo per trasmettere come se fosse un Beacon (richiede Android 5.0)

##BleAdvertisement

Fa il parsing di un array di byte rappresentanti un messaggio pubblicitario BLE, trasformandolo in un numero di "Paylod Data Units" (PDUs)

##BluetoothCrashResolver

Classe utilizzata per ovviare al bug 67272 di Android. Questo bug causa il crash del BluetoothService quando faccio lo scan dei dispositivo BLE e incontro un gran numero di dispositivi.

##Callback

No documentazione

##Costruttore

    Callback(String intentPackageName) 

###Metodi

    public boolean call(Context context, String dataName, Parcelable data)
Prova a fare la callback, prima attraverso il messaggero, poi attraverso intent.

    public setIntent(Intent intent)

##CurveFittedDistanceCalculator

Classe che stima la distanza tra il dispositivo e il beacon utilizzando una curva best-fit con coefficienti configurabili. I coefficienti devono essere forniti dal chiamante e sono specifici al dispositivo utilizzato.

###Costruttore

    CurveFittedDistanceCalculator(double coefficient1, double coefficient2, double coefficient3)

###Metodi

    public double calculateDistance(int txPower, double rssi)

Calcola una stima di distanza in metri dal beacon basata sul RSSI di riferimento ad un metro e il RSSI rilevato.

##CycledLEScanCallback

No documentazione

##CycledLeScanner

No documentazione, guardando i metodi sembra la classe che si occupa di effettuare lo scan.

###Costruttore

    protected CycledLeScanner(Context context, long scanPeriod, long betweenScanPeriod, boolean backgroundFlag, CycledLeScanCallback cycledLeScanCallback, BluetoothCrashResolver crashResolver) 

###Metodi

    static CycledLeScanner createScanner(Context context, long scanPeriod, long betweenScanPeriod, boolean backgroundFlag, CycledLeScanCallback cycledLeScanCallback, BluetoothCrashResolver crashResolver)

No documentazione

    public void setScanPeriods(long scanPeriod, long betweenScanPeriod, boolean backgroundFlag)

Dice al cycler il rate di scan e se sta operando in modalità background. Il flag di modalità background viene usato nell'implementazione dello scan di Android 5.0 per fare lo switch tra le modalità LOW_POWER_MODE e LOW_LATENCY_MODE.

    protected abstract void stopScan()

No documentazione

    protected void scanLeDevice(Boolean enable)

No documentazione

    protected BluetoothAdapter getBluetoothAdapter()

No documentazione. Un BluetoothAdapter rappresenta l'adapter del dispositivo bluetooth locale. Permette di eseguire attività fondamentali del bluetooth, come istanziare la scoperta/ricerca di dispositivi bluetooth, interrogare una lista di dispositivi collegati (a coppie), instanziare un BluetoothDevice (rappresenta un dispositivo bluetooth remoto) conoscendone l'indirizzo MAC, creare un BluetoothServerSocket per ascoltare le richieste di connesioni di altri dispositivi e cercare per altri dispositivi BLE (funziona come Socket e ServerSocket di TCP/IP in Java).

##CycledLeScannerForLollipop

No documentazione, estende CycledLeScanner

##DetectionTracker

No documentazione.

###Metodi

    public static DetectionTracker getInstance()

No documentazione

     public long getLastDetectionTime()

No documentazione

    public void recordDetection()

No documentazione

##GattBeaconTracker

Tiene traccia dei beacon che sono stati visti e se sono dei beacon GATT (General ATTribute) fa li fonde (merge) assieme.

###Metodi

    public Beacon track(Beacon beacon)

Tiene traccia del beacon

##Identifier

Incapsula l'identificativo di un beacon di lunghezza arbitraria. Può incapsulare un identificativo che è un UUID a 16 bit, o un intero.

###Costruttore

    protected Identifier(byte[] value)

Crea una nuova istanza di Identifier

###Metodi

    metodi di conversione tra vari formati (int, String, byte, ecc)

##Logger

Interfaccia, utile per registrare messaggi nella android-beacon-library. Per impostare un logger personalizzato implementa questa interfaccia e impostala con

    LogManager.setLogger(Logger)

###Metodi

    void v(String tag, String message, Object... args)

Manda un messaggio di log verboso

**Parametri**

- tag: utilizzato per identificare la fonte di un messaggio di log. Di solito identifica la classe o l'activity da cui viene la chiamata di log;

- message: il messaggio che deve essere loggato;

- args: argomenti per la formattazione delle stringhe.

**Alternativa**

    void v(Throwable t, String tag, String message, Object... args)

**Parametri**

- t: eccezione che deve essere registrata nel log.

    void d(String tag, String message, Object... args)

Invia un messaggio di log di debug

##Loggers

Classe contenenti metodi statici per ottenere implementazioni differenti di Logger

###Metodi

    public static Logger empty()

Ottieni un logger che non fa nulla

    public static Logger verboseLogger()

Ottieni un logger che registra tutti i messaggi nel log di default di Android

    public static Logger warningLogger()

Ottieni un logger che registra messaggi di warning e maggiori

##LogManager

Classe final, è un manager per fare log dei beacon della libreria AltBeacon. Quello di default è Loggers.warningLogger()

###Metodi

    static void	setLogger(Logger logger)

Imposta il logger utilizzato dalla libreria

##ModelSpecificDistanceCalculator

Ottieni un DistanceCalculator appropriato per uno specifico modello Android. Utilizza una tabella per ottenere i coefficienti per il DistanceCalculator in base al modello del dispositivo

####Costruttore

    ModelSpecificDistanceCalculator(Context context, String remoteUpdateUrlString)

Ottiene il miglior DistanceCalculator possibile per il dispositivo Android

    ModelSpecificDistanceCalculator(Context context, String remoteUpdateUrlString, AndroidModel model)

Ottiene il miglior DistanceCalculator possibile per il dispositivo Android passato come argomento

###Metodi

    public double calculateDistance(int txPower, double rssi)

Niente documentazione

##ModelSpecificDistanceUpdate

No documentazione

###Metodi

    protected Void doInBackground(Void... params)

No documentazione (Void è intenzionalmente maiuscolo)

##MonitoringData

No documentazione

###Costruttore

public MonitoringData(boolean inside, Region region)

###Metodi

    public boolean isInside()

No documentazione

    public Region getRegion()

No documentazione

##MonitorNotifier

Interfaccia, implementata dalle classi che ricevono le notifiche di monitoraggio dei beacon.

###Campi dati

    static final int INSIDE

Indica che il dispositivo è dentro la Region del beacon

    static final int OUTSIDE

Indica che il dispositivo non è dentro la Region del beacon

###Metodi

    void didEnterRegion(Region region)

Chiamata quando almeno un beacon in una Region è visibile

    void didExitRegion(Region region)

Chiamata quando nessun beacon in una Region è visibile

##MonitorState

No documentazione

###Costruttore

    public MonitorState(Callback c)

###Metodi

    public Callback getCallback()

No documentazione

    public boolean markInside()

No documentazione

    public boolean isNewlyOutside()

No documentazione

    public boolean isInside()

No documentazione
##NonBeaconLeScanCallback

Interfaccia, permette un'implementazione per rilevare dispositivi BLE che non siano beacon

##Pdu

Converte una stringa di dati da uno scan BLE in un Payload Data Unit (PDU)

##RangedBeacon

No documentazione

##RangeNotifier

Interfaccia implementata dalle classi che ricevono notifiche di range del beacon

###Metodi

    void didRangeBeaconsInRegion(Collection<Beacon> beacons, Region region)

**Parametri**

- beacons: una collezione dei beacon che sono stati visti nell'ultimo secondo;
- region: l'oggetto Region che definisce i criteri per il beacon nel range.

##RangeState

No documentazione

###Costruttore

    public RangeState(Callback c)

###Metodi

    public Callback getCallback()

No documentazione

    public void addBeacon(Beacon beacon)

No documentazione

    public Collection<Beacon> finalizeBeacons()

No documentazione

##RangingData

No documentazione

###Costruttore

    RangingData(Collection<Beacon> beacons, Region region)

##Region

>This class represents a criteria of fields used to match beacons. The uniqueId field is used to distinguish this Region in the system. When you set up monitoring or ranging based on a Region and later want to stop monitoring or ranging, you must do so by passing a Region object that has the same uniqueId field value. If it doesn't match, you can't cancel the operation. There is no other purpose to this field. The region can be constructed from a multi-part identifier. The first identifier is the most significant, the second the second most significant, etc. When constructing a range, any or all of these identifiers may be set to null, which indicates that they are a wildcard and will match any value.

###Costruttori

    public Region(String uniqueId, Identifier id1, Identifier id2, Identifier id3)

Costruisce un nuovo oggetto Region da usare per fare monitoring o ranging. Gli id possono essere null

    public Region(String uniqueId, List<Identifier> identifiers)

Costruisce un nuovo oggetto Region da usare per fare monitoring o ranging

###Metodi

    public String getUniqueId()

Ritorna l'id utilizzato per iniziare/finire di fare monitoring o ranging su un'area quando si chiamano i metodi di BeaconManager

    public boolean matchesBeacon(Beacon beacon)

Controlla se un oggetto Beacon è incluso nei criteri di match della attuale Region

##RegionBootstrap

Permette all'utente di impostare un lancio in background di una app quando un utente entra in una Region. Creando e mantenendo un riferimento a questa classe si causerà uno scan in background dei beacon all'avvio del dispositivo android.

>If a matching beacon is detected, the BootstrapNotifier didEnterRegion method will be called, allowing the application to launch an Activity, send a local notification, or perform any other action desired. Using this class as described above will also cause beacon scanning to start back up after power is connected or disconnected from a device if the user has force terminated the app. IMPORTANT NOTE: The RegionBootstrap class registers an internal MonitorNotifier with the BeaconManager. If you use the RegionBootstrap, your application must not manually register a second MonitorNotifier, otherwise it will unregister the one configured by the RegionBootstrap, effectively disabling it. When using the RegionBootstrap, any custom monitoring code must therefore be placed in the callback methods in the BootstrapNotifier implementation passed to the RegionBootstrap.

###Costruttore

    RegionBootstrap(BootstrapNotifier application, List<Region> regions)

Costruttore che farà avviare la application quando si entrerà in una delle regions.

###Metodi

    void disable()

Utilizzato per disattivare ulteriori callback dopo che la prima è stata inviata

##RssiFilter

Interfaccia, può essere implementata per sovrascrivere le misure e il filtraggio dei valori Rssi

###Metodi

    void addMeasurement(Integer rssi)

No documentazione

    boolean noMeasurementsAvailable()

No documentazione

    double calculateRssi()

No documentazione

##RunningAverageRssiFilter

Calcola un valore Rssi sulla base di una lista di valori di Rssi arbitrari (la media viene calcolata come una semplice media matematica)

###Costruttore

    public RunningAverageRssiFilter()

###Metodi

    public void addMeasurement(Integer rssi)

No documentazione

    public boolean noMeasurementsAvailable()

No documentazione

    public double calculateRssi()

No documentazione

##ScanFilterUtils

No documentazione, sembra che definisca metodi per impostare il filtraggio sui BeaconParser

##StartRMData

No documentazione, sembra essere la classe per accedere ai dati di una Region

###Costruttore

    StartRMData(Region region, String callbackPackageName, long scanPeriod, long betweenScanPeriod, boolean backgroundFlag) 

###Metodi

    praticamente solo metodi getSomething() per ottenere dati della classe o la Region stessa

##StartupBroadcastReceiver

No documentazione

###Costruttore

    public StartupBroadcastReceiver()

###Metodi

    public void onReceive(Context context, Intent intent)

Dato un Context (interfaccia per le informazioni globali di un ambiente di sviluppo), sembra definire che cosa fare (Intent, descrizione astratta di una azione che si vuole eseguire) alla ricezione di qualcosa


##StaticBeaconSimulator

No documentazione

###Costruttore

    public StaticBeaconSimulator()

###Metodi

    public List<Beacon> getBeacons()

No documentazione

    public void setBeacons(List<Beacon> beacons)

No documentazione

##Stats

Modulo di statistiche per il test interno delle performance della libreria

###Metodi

    public void log(Beacon beacon)

No documentazione

##Stats.Sample

Classe interna di Stats, ha una serie di campi dati necessari a Stats

##UrlBeaconUrlCompressor

Fornisce funzioni di encoding/decoding per l'URL dei beacon https://github.com/google/uribeacon (repo che spiega come vengono usati i beacon per condividere uri, li porta a fare parte dell'internet of things)