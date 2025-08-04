<?php

use Illuminate\Database\Migrations\Migration;
use Illuminate\Database\Schema\Blueprint;
use Illuminate\Support\Facades\Schema;

class CreatePenjualanTasTable extends Migration
{
    /**
     * Run the migrations.
     *
     * @return void
     */
    public function up()
{
    Schema::create('penjualan_tas', function (Blueprint $table) {
        $table->id();
        $table->date('tanggal_penjualan');
        $table->string('nama_pembeli');
        $table->string('jenis_tas');
        $table->integer('jumlah');
        $table->integer('total_harga');
        $table->timestamps();
    });
}


    /**
     * Reverse the migrations.
     *
     * @return void
     */
    public function down()
    {
        Schema::dropIfExists('penjualan_tas');
    }
}
