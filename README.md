# 2026ViewModelPattern
In 2026, the industry standard for TV apps is to move all "coordination logic" into a ViewModel. The ViewModel acts as the single source of truth, managing the list of movies and the currently selected background image.

The UI stays "dumb"—it simply observes the state and tells the ViewModel when the user moves the focus.

To make this app production-ready for 2026, you would want to add a "Detail Overlay" that appears when a user stays on a movie for more than 2 seconds.

## The 2026 ViewModel Pattern
This ViewModel uses a StateFlow to expose a single UiState object. This ensures that the background, the carousel items, and any loading indicators are always perfectly in sync.

## 1. Define a UI State to keep everything in sync

``` Kotlin
data class TvHomeUiState(
    val featuredMovies: List<Movie> = emptyList(),
    val currentBackgroundUrl: String? = null,
    val isLoading: Boolean = false
)

class TvHomeViewModel : ViewModel() {
    private val _uiState = MutableStateFlow(TvHomeUiState(isLoading = true))
    val uiState = _uiState.asStateFlow()

    init {
        loadContent()
    }

    private fun loadContent() {
        viewModelScope.launch {
            val movies = repository.getFeaturedMovies()
            _uiState.update { 
                it.copy(
                    featuredMovies = movies,
                    currentBackgroundUrl = movies.firstOrNull()?.backgroundUrl,
                    isLoading = false
                )
            }
        }
    }

    // 2. The UI calls this whenever a new item is focused
    fun onMovieFocused(movie: Movie) {
        _uiState.update { it.copy(currentBackgroundUrl = movie.backgroundUrl) }
    }
}
```

# Connecting the ViewModel to the Compose UI
In your Composable, you use collectAsStateWithLifecycle(). This is the best practice for 2026 because it automatically stops collecting data when the TV is turned off or the user switches to a different HDMI input, saving memory and CPU.
``` Kotlin
@Composable
fun TvHomeScreen(viewModel: TvHomeViewModel = viewModel()) {
    // Observe the state safely
    val state by viewModel.uiState.collectAsStateWithLifecycle()

    Box(modifier = Modifier.fillMaxSize()) {
        // LAYER 0: Dynamic Background
        ImmersiveBackground(state.currentBackgroundUrl)

        // LAYER 1: The Carousel
        if (!state.isLoading) {
            FeaturedCarousel(
                movies = state.featuredMovies,
                onItemFocused = { movie -> 
                    // Update the ViewModel when focus changes
                    viewModel.onMovieFocused(movie)
                }
            )
        }
    }
}
```

## Why this is better than "Local State"

| Feature    | Using remember (Local) | Using ViewModel (2026 Best Practice) |
| -------- | ------- | ------- |
| Rotation/Resize  | State is lost if not handled carefully.    | Survives configuration changes. |
| Deep Linking | Hard to "jump" to a specific movie.  |  Easy: Just update the VM state on start.  |
| Testing    | Hard to test UI logic.   | Unit Testable: You can test focus logic without a TV. |
| Sync |  Background might "lag" behind focus.  |  Instant: Background and List share the same State object. |












