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

>
A Beacon is identified by a unique multi-part identifier, with the first of the ordered
identifiers being more significant for the purposes of grouping beacons.
A Beacon sends a Bluetooth Low Energy (BLE) advertisement that contains these
three identifiers, along with the calibrated tx power (in RSSI) of the
Beacon's Bluetooth transmitter.
This class may only be instantiated from a BLE packet, and an RSSI measurement for
the packet.  The class parses out the identifier, along with the calibrated
tx power.  It then uses the measured RSSI and calibrated tx power to do a rough
distance measurement (the mDistance field).

###Classi interne
Beacon.Builder, classe builder per oggetti di tipo Beacon

###Campi dati
    protected static BeaconDataFactory beaconDataFactory
Utilizzato per allegare dati ad un determinato Beacon, sia localmente che nel cloud

    protected static DistanceCalculator sDistanceCalculator
Interfaccia utilizzata per calcolare una distanza approssimativa dal beacon al dispositivo

##BeaconConsumer

Un'interfaccia per una Activity o un Service che vuole interagire con i beacon. L'interfaccia viene utilizzata insieme a BeaconManager e fornice una callback quando BeaconService è pronto per essere utilizzato. Finché questa callback non viene effettuata, collocare e monitorare beacons non è possibile. Nell'esempio, una Activity implementa BeaconConsumer, la lega (fa il bind) al suo servizio, poi quando riceve la callback che conferma che il servizio è pronto, inizia a monitorare.

##BeaconData

Interfaccia, rappresenta dati lato server associati ad un beacon. Richiedere la registrazione di un servizio web per raggiungere i dati.

##BeaconDataNotifier
Interfaccia, notifica quando un dato lato server di un beacon è disponibile presso un servizio web.

##BeaconDataFactory

Interfaccia, può essere configurata per l'archivio dati (^) pubblico del beacon, o privato. In quello pubblico, puoi leggere qualsiasi valore ma scrivere solo i valori dei beacons che hai creato.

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

