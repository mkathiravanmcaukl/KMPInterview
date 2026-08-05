# KMPInterview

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
