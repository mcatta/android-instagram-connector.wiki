Example:

    public class MainActivity extends AppCompatActivity implements InstagramListener, View.OnClickListener {
    
        InstagramSession mSession;
    
        @Override
        protected void onCreate(Bundle savedInstanceState) {
            super.onCreate(savedInstanceState);
            setContentView(R.layout.activity_main);
    
            Instagram instagram = Instagram.newInstance(this, "<CLIENT_ID>", "<CLIENT_SECRET>", "http://callback");
            instagram.getSession(this);
    
            findViewById(R.id.button).setOnClickListener(this);
        }
    
        @Override
        public void onConnect(InstagramSession session) {
            this.mSession = session;
    
        }
    
        @Override
        public void onError(ConnectionError error) {
    
        }
    
        @Override
        public void onClick(View view) {
            mSession.execute("/users/self", new RequestCallback() {
                @Override
                public void onResponse(int resultCode, @Nullable String body) {
                    // body = json response
                }
            });
        }
    }
