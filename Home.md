
Introduction 

Todays tutos is about the recycle view and card view tutorial both was introduced in the material design in the lolipop
but can be used in the previous version by using the app compact v7 we will see how to use them together .
before starting it is good to know why we use them the recycle view is introduced in the Material as a kind of listView but they 
added more fix to improve performance and very easy to use 
for the cardview it allow us to display a lot of information in a kind of card that have same look and feel 

Installation

first of all we will need to install them if you are using gradle then it will be simple we simply add those lines to our build.gradle
```gradle
    compile 'com.android.support:appcompat-v7:21.0.2'
    compile 'com.android.support:cardview-v7:21.+'
    compile 'com.android.support:recyclerview-v7:21.0.+'

```
Usage
Step One we specify the cardView layout and with information that we will display in it.in our example we will display with a text and 2 button 
for details and share it will be a good exampple to see how to handle events.
our xml layout we call it cardview_row.xml will look like 
```xml
<?xml version="1.0" encoding="utf-8"?>
<android.support.v7.widget.CardView
        xmlns:android="http://schemas.android.com/apk/res/android"
        xmlns:card_view="http://schemas.android.com/apk/res-auto"
        android:layout_width="match_parent"
        card_view:cardCornerRadius="5dp"
        android:layout_height="match_parent"
        android:layout_margin="5dp">
    <RelativeLayout
            android:layout_width="match_parent"
            android:layout_height="match_parent"
            >
        <ImageView
                android:id="@+id/image"
                android:src="@drawable/ic_launcher"
                android:scaleType="centerCrop"
                android:layout_width="match_parent"
                android:layout_height="100dp"/>
        <TextView
                android:background="@android:color/transparent"
                android:id="@+id/firstText"
                android:textColor="@color/text_primary"
                android:textScaleX="2"
                android:textStyle="bold|italic"
                android:text="Text uppon the Image"
                android:layout_width="wrap_content"
                android:layout_height="wrap_content"
                android:layout_alignBottom="@+id/image"
                android:layout_centerHorizontal="true"
                android:layout_marginBottom="6dp"/>
        <TextView
                android:id="@+id/secondText"
                android:text="another text bottom of the image"
                android:layout_width="wrap_content"
                android:layout_height="wrap_content"
                android:gravity="left"
                android:textStyle="bold"
                android:layout_below="@+id/image"
                android:layout_alignParentLeft="true"/>

        <Button android:layout_width="wrap_content"
                android:paddingLeft="3dp"
                android:textColor="@color/holo_black_dark"
                android:layout_height="wrap_content"
                android:text="Partager"
                android:background="@android:color/transparent"
                android:id="@+id/partager" android:layout_below="@+id/secondText"
                android:layout_alignParentLeft="true" android:layout_marginTop="3dp"/>

        <Button android:layout_width="wrap_content"
                android:paddingLeft="3dp"
                android:textColor="@color/primary"
                android:layout_height="wrap_content"
                android:id="@+id/details"
                android:text="Details"
                android:background="@android:color/transparent"
                android:layout_alignTop="@+id/partager"
                android:layout_centerHorizontal="true"/>

    </RelativeLayout>

</android.support.v7.widget.CardView>

```
after that we create the recycle view layout (in another word a listView where their is an improvement in performance ) it will be like that
```xml
<?xml version="1.0" encoding="utf-8"?>
<LinearLayout xmlns:android="http://schemas.android.com/apk/res/android"
              android:orientation="vertical"
              android:layout_width="match_parent"
              android:layout_height="match_parent">
    <include layout="@layout/toolbar" android:id="@+id/ttoolbar"/>


        <android.support.v7.widget.RecyclerView
                android:id="@+id/my_recycler_view"
                android:layout_width="match_parent"
                android:layout_height="match_parent"
                android:layout_margin="5dp"
                android:scrollbars="vertical" />
    
</LinearLayout>


```
thats all we need concerning the xml usage now we create the model wich will contain the data that will be displayed it not necessary
but recommanded in programming good practice 
```java
package mamad.haxor.tutorecycleview.app;

import java.io.Serializable;

/**
 * Created by mamadhaxor on 22/01/15.
 */
public class ItemsModel implements Serializable
{
    private String firstText;
    private String secondText;
    private int image;

    public String getFirstText() {
        return firstText;
    }

    public void setFirstText(String firstText) {
        this.firstText = firstText;
    }

    public String getSecondText() {
        return secondText;
    }

    public void setSecondText(String secondText) {
        this.secondText = secondText;
    }

    public int getImage() {
        return image;
    }

    public void setImage(int image) {
        this.image = image;
    }
}

import java.io.Serializable;
import java.util.ArrayList;
import java.util.List;

/**
 * Created by mamadhaxor on 22/01/15.
 */
public class ItemsModelList implements Serializable
{
    private int itemCount = 0;
    private List<ItemsModel> itemsModels;
    public ItemsModelList()
    {
        itemsModels = new ArrayList<ItemsModel>();
    }
    public void addItem(ItemsModel itemsModel)
    {
        itemsModels.add(itemsModel);
        itemCount++;
    }
    public int getItemCount()
    {
        return itemsModels.size();
    }
    public ItemsModel getItem(int index)
    {
        return itemsModels.get(index);
    }
}

```
now that we have created the the model and layout all we have to do is to create our recycleView Adapter ...it very different from 
the adapters that we used to use in listView or gridView .if you remember one of types to improve the performances in listview
was to create a holder here with recycleView adapters it act like that ..any way a well commented code will be enought
```java
//the recycle view code 

import android.graphics.Bitmap;
import android.graphics.BitmapFactory;
import android.support.v7.widget.RecyclerView;
import android.util.Log;
import android.view.LayoutInflater;
import android.view.View;
import android.view.ViewGroup;
import android.widget.Button;
import android.widget.ImageView;
import android.widget.TextView;


public class recycleViewAdapter extends RecyclerView.Adapter<recycleViewAdapter.ViewHolder>
{
    private ItemsModelList data;
    recycleViewAdapter(ItemsModelList data)
    {
        this.data = data;
    }

    // Create new views (invoked by the layout manager)
    @Override
    public ViewHolder onCreateViewHolder(ViewGroup viewGroup, int i) {
        // create a new view
        View view = LayoutInflater.from(viewGroup.getContext()).inflate(R.layout.cardview_row, viewGroup, false);
        return new ViewHolder(view);
    }


    // Replace the contents of a view (invoked by the layout manager)
    @Override
    public void onBindViewHolder(ViewHolder viewHolder, final int i) {
        ItemsModel itemsModel = data.getItem(i);
        viewHolder.firstText.setText(itemsModel.getFirstText());
        Bitmap bitmap = BitmapFactory.decodeResource(viewHolder.view.getResources(), itemsModel.getImage());
        viewHolder.imageView.setImageBitmap(bitmap);
        viewHolder.secondText.setText(itemsModel.getSecondText());
        viewHolder.details.setOnClickListener(new View.OnClickListener() {
            @Override
            public void onClick(View v) {
                /*
                Bundle bundle = new Bundle();
                bundle.putSerializable("data", data);
                bundle.putInt("pos", i);
                Intent intent = new Intent(viewHolder.view.getContext(), DetailActivity.class);
                intent.putExtras(bundle);
                viewHolder.view.getContext().startActivity(intent);
                */
                Log.i("Clicked on item", "just clicked on item "+ i);
            }
        });
    }

    // Return the size of your dataset (invoked by the layout manager)
    @Override
    public int getItemCount() {
        return data.getItemCount();
    }

    // Provide a reference to the views for each data item
    // Complex data items may need more than one view per item, and
    // you provide access to all the views for a data item in a view holder
    public static class ViewHolder extends RecyclerView.ViewHolder
    {
        public TextView firstText;
        public ImageView imageView;
        public TextView secondText;
        public Button details;
        public Button share;
        public View view;

        public ViewHolder(View itemView) {
            super(itemView);
            this.view = itemView;
            details = (Button)view.findViewById(R.id.details);
            share = (Button)view.findViewById(R.id.partager);
            firstText = (TextView)view.findViewById(R.id.firstText);
            imageView = (ImageView)view.findViewById(R.id.image);
            secondText = (TextView)view.findViewById(R.id.secondText);
        }
    }
}


```
as u see its more easy to use than  the old method with list views. we can handle the event in the onBindViewHolder in this method 
we have access to the item and it position so it easier to handle events in this method
all we have to do now is to create the activity which will contain the recycleView and its items (cardViews) 
MainActivity will look like this 
```java
package mamad.haxor.tutorecycleview.app;

import android.app.Activity;
import android.os.Bundle;
import android.support.v7.app.ActionBarActivity;
import android.support.v7.widget.LinearLayoutManager;
import android.support.v7.widget.RecyclerView;
import android.support.v7.widget.Toolbar;
import android.view.Menu;
import android.view.MenuItem;

public class MainActivity extends ActionBarActivity
{
    private Toolbar toolbar;
    private RecyclerView recyclerView;
    private RecyclerView.Adapter adapter;
    private RecyclerView.LayoutManager layoutManager;
    private ItemsModelList data = new ItemsModelList();

    @Override
    protected void onCreate(Bundle savedInstanceState) {
        super.onCreate(savedInstanceState);
        data.addItem(new ItemsModel(R.drawable.monkey_junky_funy, "Asian Town", "another text"));
        data.addItem(new ItemsModel(R.drawable.monkey_junky_funy, "Asian Town", "another text"));
        data.addItem(new ItemsModel(R.drawable.monkey_junky_funy, "Asian Town", "another text"));
        data.addItem(new ItemsModel(R.drawable.monkey_junky_funy, "Asian Town", "another text"));
        data.addItem(new ItemsModel(R.drawable.monkey_junky_funy, "Asian Town", "another text"));

        setContentView(R.layout.items_layout);
        recyclerView = (RecyclerView)findViewById(R.id.my_recycler_view);
        //recyclerView.setHasFixedSize(true);

        layoutManager = new LinearLayoutManager(this);
        recyclerView.setLayoutManager(layoutManager);

        adapter = new recycleViewAdapter(data);
        recyclerView.setAdapter(adapter);
        toolbar = (Toolbar)findViewById(R.id.ttoolbar);
        toolbar.setTitle("Tutorial RecycleView");
        setSupportActionBar(toolbar);
    }
}

```
hope it was clear 
