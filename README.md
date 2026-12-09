# KMPInterviewQuestionAndAnswers

 1. **Example key-value/secure storage without expect and actual mechanism**

   1. Interface in commonMain

           // commonMain/storage/KeyValueStorage.kt
          interface KeyValueStorage {
              fun putString(key: String, value: String)
              fun getString(key: String): String?
              fun remove(key: String)
          }

   Shared logic depends only on this abstraction:

               // commonMain/auth/SessionRepository.kt
          class SessionRepository(
              private val storage: KeyValueStorage,
          ) {
              fun saveToken(token: String) = storage.putString(KEY_TOKEN, token)
          
              fun currentToken(): String? = storage.getString(KEY_TOKEN)
          
              fun logout() = storage.remove(KEY_TOKEN)
          
              companion object {
                  private const val KEY_TOKEN = "auth_token"
              }
          }

   2. Platform implementations
  
            // androidMain/storage/AndroidKeyValueStorage.kt
          
            class AndroidKeyValueStorage(
                private val prefs: SharedPreferences,
            ) : KeyValueStorage {
                override fun putString(key: String, value: String) {
                    prefs.edit().putString(key, value).apply()
                }
            
                override fun getString(key: String): String? = prefs.getString(key, null)
            
                override fun remove(key: String) {
                    prefs.edit().remove(key).apply()
                }
            }


            // iosMain/storage/IosKeyValueStorage.kt
      
            class IosKeyValueStorage(
                private val defaults: NSUserDefaults = NSUserDefaults.standardUserDefaults,
            ) : KeyValueStorage {
                override fun putString(key: String, value: String) {
                    defaults.setObject(value, forKey = key)
                }
            
                override fun getString(key: String): String? =
                    defaults.stringForKey(key)
            
                override fun remove(key: String) {
                    defaults.removeObjectForKey(key)
                }
            }

   3. Wire it up
     
               // commonMain
               val sharedModule = module {
                   single { SessionRepository(get()) }
               }
               
               // androidMain — needs a Context, provided at startup
               val androidModule = module {
                   single<KeyValueStorage> {
                       AndroidKeyValueStorage(get<Context>().getSharedPreferences("app", Context.MODE_PRIVATE))
                   }
               }
               
               // iosMain
               val iosModule = module {
                   single<KeyValueStorage> { IosKeyValueStorage() }
               }


Or the tiny expect/actual factory (no DI framework)

Notice Android needs a Context but iOS doesn't — the factory hides that asymmetry behind one common signature:

         // commonMain
         expect fun provideKeyValueStorage(): KeyValueStorage
         
         // androidMain — Context injected via an app-level holder set in Application.onCreate()
         actual fun provideKeyValueStorage(): KeyValueStorage =
             AndroidKeyValueStorage(
                 AppContextHolder.context.getSharedPreferences("app", Context.MODE_PRIVATE),
             )
         
         // iosMain
         actual fun provideKeyValueStorage(): KeyValueStorage = IosKeyValueStorage()
